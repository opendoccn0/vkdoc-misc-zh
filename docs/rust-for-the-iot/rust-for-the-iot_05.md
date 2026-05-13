# 3. 文件上传与解析

在上一章中，我们概述了应用程序的设计，包括我们的微服务架构。该架构的一部分是启动管道，使 `upload_svc` 能够调用 `retrieval_svc`。不过，上一章我们主要关注两件事：为 Web 服务器设置 Iron，以及创建数据库来存储媒体文件。大部分编码工作集中在检索服务以及将其与数据库集成以存储评论和媒体数据上。在本章中，我们将扩展并深入探讨上传服务。我们将研究如何上传、下载和解析媒体数据。媒体数据通常包含关于它的额外信息，告诉我们曲目、作者、使用的摄像头等，这些都是存储在数据库中的良好元数据。

在我们开始编码之前，你应该去创建 `upload_svc`。我们不会从头开始构建它，因为你刚刚才做过。我们不会从头开始启动上传服务。它将是你典型的 Iron 框架应用程序，带有错误链和日志记录器。这应该相对容易，因为你在前一章刚刚编写了相同的结构。

但我们更想深入探讨的是我们 IoT 应用的文件上传过程——上传文件并将其存储在我们的系统上，以及解析文件的元数据以获取我们可以提供给检索的信息。我们将只专注于视频和静态图像文件，并处理来自这些文件的数据。然而，许多相同的代码可以扩展到音频和其他格式。我们将研究各种 crate，这些 crate 将帮助我们解析图像和视频数据以及存储这些文件。此外，我们还将回到检索服务，展示如何存储从上传文件中获取的元数据。在后面的章节中，我们将展示如何对媒体数据执行更多查询。

## 目标

在本章之后，你应该学会编写以下代码：

1.  将媒体文件上传到上传服务。
2.  从图像文件解析 EXIF 数据。
3.  从视频文件解析视频数据。
4.  从上传服务调用检索服务。
5.  将元数据存储到数据库中。

有许多不同的视频和图像类型，使用图像和视频解析器时可以收集和分析相当多的数据。我们将获得的元数据范围包括相机曝光、光圈、日期和时间，甚至可用的 GIS 位置。我们不会过多关注数据的个别部分，而是将其视为一个整体；由你来对数据执行任何有趣的查询或任务。

## 解析图像数据

如果你曾经用手机拍过照或上传过图片到 Facebook 等网站，你会注意到图片通常显示有关拍摄地点的详细信息。此外，如果你的计算机或查看器上安装了任何现代操作系统，它们会显示任何图像的元数据。以我的示例为例，我使用的是 OSX，当你点击一张图片时，你会发现大量信息，从位置到拍摄设备、分辨率、光圈等（Windows 或 Linux 操作系统应该类似）。这些信息对于了解图片的拍摄条件以用于学习和编辑目的是有用的。在图 3-1 中，我点击了一张我拍摄的我的一只猫的图片。

![../images/481443_1_En_3_Chapter/481443_1_En_3_Fig1_HTML.jpg](img/481443_1_En_3_Fig1_HTML.jpg)

图 3-1

显示一只猫的图片及其详细信息

显示的这些信息都作为 EXIF 数据存储在图片中。

### EXIF

但什么是 EXIF？EXIF 代表可交换图像文件格式，是 1995 年创建的标准，规定了数字图像和声音的格式。EXIF 结构借鉴了标签图像文件格式 (TIFF) 使用的结构，并且该标准与各种 TIFF 格式之间存在结构重叠。EXIF 数据以预定义结构嵌入图像本身；因此，有各种解析器可以解析数据，因为该格式是一个标准。这意味着我们可以自己解析数据，或者更轻松地使用现有的 crate 来简化我们的工作。



### Kamadak EXIF

市面上有不少 EXIF 解析库可供选择。这就引出了一个问题：该选哪一个？我挑选 EXIF 解析器时主要有两个要求：

1.  一个得到持续维护的解析器（顺便一提，从撰写本章到完成本书期间，这个库就进行了两次小版本升级）。
2.  一个**纯 Rust 编写的**解析器。

第二点对于性能和安全性至关重要。我们本可以选择一个封装了 C 库的 Rust 库，或者让应用程序通过`std::process::Command`调用 shell 命令——呃。但无论哪种选择都会损害性能和安全性。甚至还有一个库封装了一个维护良好、性能优异的 Go 库。然而，我希望避免所有这些情况，确保安全性，并坚持使用纯 Rust 编写的库。使用`kamadak`时唯一需要考虑的限制是，它只支持 TIFF、JPEG 和 HEIF（iOS 最常用）文件；不过，这对我们的用例来说没问题。代码清单 3-1 引用了`kamadak`库。

```rust
kamadak-exif = "0.5.1"
chrono = { version = "0.4", features = ["serde"] }
```
**代码清单 3-1**
在`upload_svc/Cargo.toml`中安装的`kamadak-exif`解析器

你会注意到我们还包含了`chrono`库。该库用于在结构体与字符串或日期时间数据的长格式表示之间进行转换。这个库遵循 ISO 8601 日期和时间格式标准（[`www.iso.org/iso-8601-date-and-time-format.html`](https://www.iso.org/iso-8601-date-and-time-format.html)），并且被广泛应用于各种 Rust 库中。此外，我们包含了`serde`特性，以便处理包含日期时间数据的`结构体`的序列化和反序列化。我们将使用该库中包含的`DateTime`结构体在整个应用程序中表示日期时间，更具体地说，在本章中用于处理来自 EXIF 数据的日期时间戳。

### 数据结构

该解析器将从文件中获取大量数据；我们将使用其中的许多数据来存储到数据库，但并非全部。如果你深入研究这个库，还可以获取更多信息。这里展示的只是可用数据的一个小子集。我们将在后面的章节中扩展这些数据；目前，代码清单 3-2 反映了我们实际关注的标签。

*   ➀ `ImageMetaData`结构体。
*   ➀ 用于存储我们 GIS 数据的`Point`数据结构。

```rust
#[derive(Deserialize, Serialize, Debug)]
pub struct ImageMetaData { // ①
    exif_version: Option<f64>,
    x_pixel_dimension: Option<i64>,
    y_pixel_dimension: Option<i64>,
    x_resolution: Option<i64>,
    y_resolution: Option<i64>,
    date_of_image: Option<DateTime<Utc>>,
    flash: Option<String>,
    make: Option<String>,
    model: Option<String>,
    exposure_time: Option<String>,
    f_number: Option<String>,
    aperture_value: Option<f64>,
    gps_point: Option<Point>,
    altitude: Option<f64>,
    speed: Option<f64>,
    media_item_id: Uuid,
}

impl ImageMetaData {
    pub fn empty(id: Uuid) -> ImageMetaData {
        ImageMetaData {
            exif_version: None,
            x_pixel_dimension: None,
            y_pixel_dimension: None,
            x_resolution: None,
            y_resolution: None,
            date_of_image: None,
            flash: None,
            make: None,
            model: None,
            exposure_time: None,
            f_number: None,
            aperture_value: None,
            gps_point: None,
            altitude: None,
            speed: None,
            media_item_id: id
        }
    }
}

// 这是从 diesel-geography::GeogPoint 复制的，这使得 JSON 转换更容易
#[derive(Deserialize, Serialize, Debug)]
pub struct Point { // ②
    pub x: f64, // 经度
    pub y: f64, // 纬度
    pub srid: Option<i32>, // 空间参考标识符
}
```
**代码清单 3-2**
用于图像元数据的`Image` EXIF 数据结构，位于`upload_svc/src/parsers/image.rs`

第一个`结构体`相当不言自明；它包含了我们将要使用的所有字段，以及我们从 EXIF 数据中检索到的相应数据类型。我们将它们全部声明为可选类型，因为根据相机、图像等因素，并非所有字段都会被报告。分辨率是一个相当常见的字段，因为任何图像默认都会有一定的分辨率（是否在 EXIF 数据中报告则取决于记录它的设备）。

第二个`结构体`包含我们的经纬度信息。这个结构体要求更严格，因为我们需要保持与`diesel` GIS 使用的字段和类型相同，并且我们正在模仿我们将要存储到数据库中的`GIS`库的结构。保持结构一致将在我们向检索服务发送`JSON`以存储数据时更容易。

### 读取图像

为了读取图像，我们将打开图像文件，并将一个缓冲读取器传递给`exif`读取器。在代码清单 3-3 中，我们将使用该读取器解析各个字段。

*   ➀ 使用从 EXIF 数据读取的数据创建`ImageMetaData`。

```rust
pub fn parse(media_id: Uuid, file_path: &str) -> Result<ImageMetaData, Error> {
    let file = File::open(file_path).unwrap();
    let reader_result = Reader::new().read_from_container(
        &mut BufReader::new(&file));

    match reader_result {
        Ok(reader) => {
            // 创建图像数据
            Ok(ImageMetaData { // ①
                exif_version: get_float(&reader, Tag::ExifVersion),
                x_pixel_dimension: get_int(&reader, Tag::PixelXDimension),
                y_pixel_dimension: get_int(&reader, Tag::PixelYDimension),
                x_resolution: get_int(&reader, Tag::XResolution),
                y_resolution: get_int(&reader, Tag::YResolution),
                date_of_image: get_datetime(&reader, Tag::DateTime),
                flash: get_flash(&reader),
                make: get_string(&reader, Tag::Make),
                model: get_string(&reader, Tag::Model),
                exposure_time: get_string(&reader, Tag::ExposureTime),
                f_number: get_string(&reader, Tag::FNumber),
                aperture_value: get_float(&reader, Tag::ApertureValue),
                gps_point: get_geo(&reader),
                altitude: get_float(&reader, Tag::GPSAltitude),
                speed: get_float(&reader, Tag::GPSSpeed),
                media_item_id: media_id
            })
        },
        Err(e) => {
            // 如果没有 EXIF 数据，可能会发生这种情况
            warn!("Error :: {:?}", e);
            Ok(ImageMetaData::empty(media_id))
        }
    }
}
```
**代码清单 3-3**
我们用于图像数据的解析器，位于`upload_svc/src/parsers/image.rs`

在初始化我们的数据时，每一行都由一个用于获取类型的“getter”和一个`Tag`组成。“getter”将对应于你正在设置的类型。方法的第二个字段是我们尝试检索的 EXIF 数据类型。这是一个由`kamadak-exif`库设置的枚举。

`get_float`、`get_int`等都是用于检索数据并返回正确类型的自定义方法。这些包装函数使我们在最初创建结构体时更容易获取数据。这些方法将根据我们访问的数据类型执行转换。在下一节中，我们将详细介绍每个解析器。



### 解析数据类型

我们将创建四种相当标准的解析类型，以及两种针对我们正在检索的数据高度定制的解析器：

*   整数
*   浮点数
*   字符串
*   日期时间
*   闪光灯的布尔值
*   GIS 坐标

前四种相当直接；GIS 那个更复杂一些，但我们只有一组坐标，而闪光灯解析是独特的，因为我们需要解析一段字符串文本来生成一个布尔值。我们将逐一介绍每个解析器，并花特别的时间在 GIS 解析器上。

让我们从更标准的解析器开始：浮点数、整数和字符串，见代码清单 3-4。

*   ➀ 我们的浮点数解析器匹配有理数并转换为浮点数。
*   ➁ 整数解析器将值解析为单位。
*   ➂ 使用标准的 `display_as` 函数，然后将字符串切片转换为字符串。

```rust
fn get_float(reader: &Exif, tag: Tag) -> Option {
    reader.get_field(tag, In::PRIMARY)
        .and_then(|field| match field.value {
            Value::Rational(ref vec) if !vec.is_empty() => Some(vec[0].to_f64()), // ①
            _ => None
        })
}

fn get_int(reader: &Exif, tag: Tag) -> Option {
    reader.get_field(tag,In::PRIMARY)
        .and_then(|field| field.value.get_uint(0) ) // ②
}

fn get_string(reader: &Exif, tag: Tag) -> Option {
    reader.get_field(tag,In::PRIMARY)
        .and_then(|field| Some(field.value.display_as(tag).to_string()) ) // ③
}
```

**代码清单 3-4**
浮点数、整数和字符串的解析器，位于 `upload_svc/src/parsers/image.rs`

这些都是相当直接的匹配器；你会注意到我使用了 `and_then` 函数，如果 `Option` 没有 `Some` 值，它只会返回 `None`。这是一种编写上的快捷方式，而不是使用常规的匹配器。

接下来我们看看日期解析函数。我们从系统接收的日期是 ASCII 格式，如 `2013-08-30 13:06:55.933`；我们希望将其转换为协调世界时（UTC）时间戳，然后发送给检索服务进行存储。在代码清单 3-5 中，我们有日期转换函数。

*   ➀ 包含该 trait 以使用 `Utc.datetime_from_str`。
*   ➁ 将日期时间字段作为字符串检索。
*   ➂ 将日期时间从字符串格式转换为 `DateTime<Utc>`。

```rust
use chrono::{Utc, DateTime as DT};

fn get_datetime(reader: &Exif, tag: Tag) -> Option {
    use chrono::offset::TimeZone; // ①
    match reader.get_field(tag, In::PRIMARY) {
        Some(field) => {
            let val = field.value.display_as(tag).to_string(); // ②
            Utc.datetime_from_str(val.as_str(), "%Y-%m-%d %H:%M:%S").ok() // ③
        },
        None => None
    }
}
```

**代码清单 3-5**
解析字段以获取日期时间，位于 `upload_svc/src/parsers/image.rs`

在这里，我们首先将字段作为字符串检索，作为转换为 `DateTime<Utc>` 之前的中间步骤；前面的格式与我们用于解析字符串的格式相同。实际的解析器返回一个 `Result` 结构体，但由于我们想要一个 `Option<>`，我们在末尾使用了 `ok()` 函数将 `Result` 转换为 `Option`。它将把任何没有错误的 `Result` 转换为 `unwrap()` 的 `Some()`，而任何为 `Err` 的 `Result` 将返回为 `None`。

闪光灯解析有点有趣，因为它返回一个包含闪光灯是否触发及其类型的字符串。然而，我只关心闪光灯是否被触发。如果闪光灯被触发，`display_as` 将返回一个类似于 “fired, no return light detection function, forced” 的字符串。我们不关心细节；我们只关心文本中的 “fired” 部分；因此，我们将检查字符串是否以 “fired” 开头；如果是，我们将返回一个布尔值，如代码清单 3-6 所示。

```rust
fn get_flash(reader: &Exif) -> Option {
    match get_string(&reader, Tag::Flash) {
        Some(flash) => {
            Some(flash.starts_with("fired"))
        },
        None => None
    }
}
```

**代码清单 3-6**
检查闪光灯是否被触发，位于 `upload_svc/src/parsers/image.rs`

### 解析 GIS

地理信息系统（GIS）最初由 Roger Tomlinson 在 1968 年提出，作为一个跟踪加拿大农村土地能力的系统。然而，直到 1986 年，人们才开始将 GIS 用于个人计算机，到了 20 世纪，随着互联网以及查看和分析 GIS 数据的需求，它更是爆炸式增长。今天，它在我们的现代生活中无处不在，世界上一些政府用它来了解其公民的一切行为。我们将把它用于更无害的目的，即能够确定我们的照片或视频是在哪里拍摄的。

让我们从检索数据开始。最终目标是将数据存储到支持 GIS 的数据库中。我们在前一章安装的 Postgres GIS 数据库将允许（当存储正确时）我们基于位置进行查询。数据库为 GIS 所需的格式是纬度和经度的十进制度数；然而，这不是我们从 `exif` crate 检索到的格式。该 crate 将返回图像位置的度、分、秒和参考（N, S, E, W）。我们需要将它从度分秒（DMS）转换为十进制度数。转换后，1 度 0 分 0 秒等于 1.0。每 60 分钟你将有另一个度；因此，在计算时，度也可以被认为是小时。十进制值也使用正值或负值；这是根据 DMS 使用 N/S/E/W 符号翻译的，其中北和东为正，南和西为负，对应于它们的纬度和经度。

在代码清单 3-7 中，你将看到如何从 EXIF 数据中检索这些对象以便进行转换。

*   ➀ DMS 从 `exif` crate 以度、分、秒的顺序作为向量传入。
*   ➁ 计算参考因子，北和东始终为正数，南和西为负数。

```rust
fn calculate_pointe(reader: &Exif, dms: Tag, dms_ref: Tag) -> f64 {
    // get latitude
    match reader.get_field(dms, In::PRIMARY) {
        Some(field) => {
            match field.value {
                Value::Rational(ref vec) if !vec.is_empty() => { // ①
                    let deg = vec[0].to_f64();
                    let min = vec[1].to_f64();
                    let sec = vec[2].to_f64();
                    let ref_factor = calculate_ref(&reader, dms_ref);
                    convert_point(deg, min, sec) * ref_factor
                },
                _ => 0.0
            }
        },
        None => 0.0
    }
}

/// Convert longitude values that are in the western hemisphere or
/// latitude values that are in the southern hemisphere to negative decimal degree values.
/// f64 cause we are going to multiply it
fn calculate_ref(reader: &Exif, dms_ref: Tag) -> f64 {
    match get_string(&reader, dms_ref) {
        Some(field) => {
            match (field.as_ref()) { // ②
                "N" => 1.0,
                "S" => -1.0,
                "E" => 1.0,
                "W" => -1.0,
                _ => 1.0
            }
        },
        None => 1.0
    }
}
```

**代码清单 3-7**
准备 DMS 数据以转换为点，位于 `upload_svc/src/parsers/image.rs`

代码清单 3-8 展示了我们如何为一个十进制度数计算它。将 DMS 转换为十进制度数的方法相当简单，只要记住 1 度等于 1 小时，等于 60 分钟或 3600 秒。因此，公式是 `十进制度数 = 度 + (分/60) + (秒/3600)`。

*   ➀ 使用我们之前讨论的公式将 DMS 转换为 DD。

```rust
fn convert_point(deg: f64, min: f64, sec: f64) -> f64 {
    (deg + (min / 60.0 ) + (sec / 3600.0 ) ) // ①
}
```

**代码清单 3-8**
最终的度分秒到点的转换，位于 `upload_svc/src/parsers/image.rs`

现在我们有了一切进行转换的条件，代码清单 3-9 展示了如何将它们组合成一组。


```rust
fn `get_geo`(`reader`: &`Exif`) -> Option {
    let `latitude` = `calculate_pointe`(&`reader`, `Tag::GPSLatitude`, `Tag::GPSLatitudeRef`);
    let `longitude` = `calculate_pointe`(&`reader`, `Tag::GPSLongitude`, `Tag::GPSLongitudeRef`);
    if `latitude` == 0.00 || `longitude` == 0.0 {
        None
    }
    else {
        Some(`Point` {
            x: `longitude`,
            y: `latitude`,
            srid: None
        })
    }
}
```
**代码清单 3-9**
将我们的 GEO 坐标转换为 GIS DD 点，位于 `upload_svc/src/parsers/image.rs`

我们获取纬度和经度，然后先设置经度再设置纬度，这样我们转换的 DMS 值就会像 `[37.39, -15.25]` 这样。

## 解析视频数据

视频数据不像图像数据那样有嵌入在文件中的 EXIF 数据可供读取；这部分是由于视频的性质。视频不是一张静态图片，而是一系列帧的集合，并且数据沿着每个轨道和片段中移动，这些都可以被解析。因此，你所拥有数据的属性可以沿着视频的时间轴进行调整。其中大部分数据是关于视频本身的：大小、时长、宽度和高度，以及编解码器。我们主要将这些数据提供给视频播放器，以便知道如何读取数据并将其呈现给用户，因为不同的编解码器需要不同的方式来输出音频和视频。此外，这些解析器通常可以有头部数据，用于存储额外信息，例如你的 GIS 坐标或其他用户特定信息。这对于你的移动设备能够标记视频拍摄地点非常有用。

创建视频解析器并非易事；可供选择的解析器种类并不多。然而，确实有一个，而且是一个非常出色的解析器，如 **代码清单 3-10** 所示。你可能还记得，Rust 最初是一个 Mozilla 项目，因此，有一个很好的 `mp4parser` 用于获取 Firefox 的轨道元数据，并且它也是开源的 ([`https://github.com/mozilla/mp4parse-rust`](https://github.com/mozilla/mp4parse-rust))。我们将使用这个解析器来解析我们的轨道和其他数据。不幸的是，这个解析器无法解析一些其他杂项头部数据，如 GIS 数据。这很遗憾，但也许有空闲时间阅读本书的某位读者会深入研究并修复它（暗示）。

### Mp4Parser

首先在我们的 `Cargo.toml` 中引用 mp4 解析器。

```toml
mp4parse = "0.11.2"
```
**代码清单 3-10**
MP4Parser，位于 `upload_svc/Cargo.toml`

### 我们的数据结构

在开始解析之前，让我们弄清楚我们将为视频提取哪些类型的数据。与图像解析类似，解析器提供了相当多的数据可供检索。由于我们主要将数据用于分析，而不是与播放相关的信息，因此我们只关心一小部分数据。我们将要检索的大部分数据围绕视频和音频的质量、大小等方面。在视频方面，我们将检索以下内容：

*   时长 – 视频的毫秒数
*   宽度 – 视频显示的像素宽度
*   高度 – 视频显示的像素高度
*   编解码器 – 用于编码视频的编解码器的字符串表示

对于音频，我们将检索与音频质量相关的两个字段：

*   时长 – 音频轨道的持续时间长度
*   编解码器 – 字符串表示

我们在 **代码清单 3-11** 的 `VideoMetaData` 结构体中表示所有这些数据。

*   ➀ 当我们需要将这个结构体序列化为 JSON 对象以发送到检索服务时，`Serialize` 和 `Deserialize` 将是必要的。
*   ➁ `VideoMetaData` 结构体及其组成部分。
*   ➃ 创建新结构体的实现。

```rust
#[derive(Deserialize, Serialize, Debug)] ①
pub struct VideoMetaData { ②
    video_duration: Option<u64>,
    video_width: Option<u32>,
    video_height: Option<u32>,
    video_codec: Option<String>,
    audio_track_id: Option<u32>,
    audio_codec: Option<String>,
    media_item_id: Uuid,
}
impl VideoMetaData { ③
    fn new(id: Uuid) -> VideoMetaData {
        VideoMetaData {
            video_duration: None,
            video_width: None,
            video_height: None,
            video_codec: None,
            audio_track_id: None,
            audio_codec: None,
            media_item_id: id,
        }
    }
}
```
**代码清单 3-11**
`VideoMetaData` 结构体，位于 `upload_svc/src/parsers/video.rs`

在这里，我们将所有字段都默认为可选类型 (`Option`)，因为我们不确定根据视频类型会提供哪些数据。此外，我们解析数据的方式是遍历每个轨道，在每个时间点查找相关信息，因此在数据初始化时，除非我们将它们设置为中间变量，否则我们不会拥有所有数据。这与图像数据不同，图像数据很容易在一个方法中创建完毕。因此，我们创建了一个 `new` 方法，将所有数据初始化为 `None` 作为起点。

### 视频解析

与我们的图像解析器类似，我们将从传递文件路径开始（参见清单 3-12）；如果将来出于其他目的使用这个模块，这将使其更加自包含。然后，`mp4parse` crate 将负责把文件解析到`context`对象中。

*   ➀ 创建一个新的`MediaContext`对象来存储读取数据的输出。
*   ➁ 解析器从文件中读取数据并将其存入媒体上下文。
*   ➂ 我们将对象传递给函数以创建元数据。

```rust
pub fn parse(uuid: Uuid, file_path: &str) -> Result {
    use crate::errors::ErrorKind::Mp4Parse;
    let mut file = File::open(file_path)?;
    let mut context = MediaContext::new(); ①
    match mp4parse::read_mp4(&mut file, &mut context) { ②
        Ok(_) => {
            // return the meta data
            Ok(create_meta_data(uuid, context)) ③
        },
        Err(e) => {
            warn!(“Error reading Mp4 : {:?}”, e);
            // return a blank object
            Ok(VideoMetaData::new(uuid))
        }
    }
}
```
**清单 3-12** 初始化文件读取，位于 `upload_svc/src/parsers/video.rs`

让`read_mp4`执行解析工作，可以使该 crate 优化大文件的解析，而不必由我们自己的代码来处理。

接下来，在清单 3-13 中，我们将获取已填充的上下文对象，并精确地从视频元数据中检索我们所需的数据，以适配我们的`VideoMetaData`模型。一个视频文件通常包含多个相互叠加的轨道；视频和音频实际上是两个不同的轨道，然后一起播放。因此，上下文将包含许多轨道，每条轨道都有不同类型的数据，所以我们需要据此解析并设置我们的`VideoMetaData`。

*   ➀ 遍历每条轨道进行解析。
*   ➁ 获取视频数据。
*   ➂ 获取音频数据。

```rust
fn create_meta_data(uuid: Uuid, context: MediaContext) -> VideoMetaData {
    info!("Movie extend box : {:?}", context.mvex);
    let mut vmc = VideoMetaData::new(uuid);
    check_tracks(context.tracks,  vmc)
}

fn check_tracks(tracks: Vec, mut vmc: VideoMetaData) -> VideoMetaData {
    for track in tracks { ①
        match track.track_type {
            mp4::TrackType::Video => { ②
                vmc.video_duration = Some(track.duration.unwrap().0);
                // Reference is here if not we will get a borrow err below
                match &track.tkhd {
                    Some(tkhd) => {
                        vmc.video_width = Some(tkhd.width);
                        vmc.video_height = Some(tkhd.height);
                    },
                    None => {}
                };
                vmc.video_codec = retrieve_codec(&track);
            },
            mp4::TrackType::Audio => { ③
                vmc.audio_track_id = Some(track.track_id.unwrap());
                vmc.audio_codec = retrieve_codec(&track);
            },
            mp4::TrackType::Metadata | mp4::TrackType::Unknown => {}
        };
    }
    vmc
}
```
**清单 3-13** 我们的视频数据解析，位于 `upload_svc/src/parsers/video.rs`

最后，作为其中的一部分，我们有一个独立的函数来帮助我们解析编解码器，见清单 3-14。

*   ➀ 获取视频编解码器。
*   ➁ 获取音频编解码器。

```rust
fn retrieve_codec(track: &Track) -> Option {
    match &track.stsd {
        Some(stsd) => {
            match stsd.descriptions.first() {
                Some(v) => {
                    match v {
                        mp4::SampleEntry::Video(v) => {
                            Some(stringify!(v.codec_type).to_string()) ①
                        },
                        mp4::SampleEntry::Audio(v) => {
                            Some(stringify!(v.codec_type).to_string()) ②
                        },
                        _ => {
                            None
                        }
                    }
                },
                None => {
                    None
                }
            }
        },
        None => {
            None
        },
    }
}
```
**清单 3-14** 获取音频编解码器，位于 `upload_svc/src/parsers/video.rs`

通过这些视频解析函数，我们已经生成了`VideoMetaData`对象所需的所有元数据；在下一节中，我们将使用视频和图像解析器来解析传入的文件。

## 文件上传

现在我们所有的解析器都已创建并准备在其模块中使用。接下来的步骤是上传文件、解析数据，并将其发送到检索服务以存储到数据库中。我们正在研究四个关键步骤：

1.  上传各种类型的数据。
2.  根据文件类型确定要使用的解析器。
3.  解析文件以获取元数据。
4.  以 JSON 格式将数据发送到检索服务。

### 上传文件

上一章中我们发送的所有请求都是简单的 HTTP 请求。我们准备了一组 JSON 数据并将其发送到端点。你在服务器上创建的大多数请求都遵循这种模型：通过搜索字段检索数据，以及更新或删除数据。这种方式行得通，因为它们都处理同一数据集。你只需发送一组 JSON 或一组请求参数。但在传输文件时，情况就不同了。我们正在发送不同类型的数据：我们发送关于文件项的普通 HTTP 请求信息，同时也发送二进制数据。我们不能像往常那样发送数据；相反，必须使用一个名为 `multipart` 的概念。`multipart` 是 W3C 规范的一部分，定义为在“将一个或多个不同的数据集组合在一个请求体中”时使用。^³ 当我们发送图像或视频数据（两者都是二进制格式）时，我们正是这样做的。我们将把文件以及文件来源设备的 UUID 发送给服务器（此外，还会发送其他默认元数据，但这里不作探讨；这是所有 HTTP 请求的标准做法）。

但需要掌握的重点是，对于文件上传，你将无法使用之前构造请求的方式。为了帮助解决这个问题，我们将使用另一个 crate，即 `multipart` crate，它将协助上传文件。这个 crate 会接收一个文件，并允许我们根据文件上传的使用方式，将其作为文本数据、文件或字节数组返回。清单 3-15 展示了我们用于上传文件的 crate。

```
# For file uploading
multipart = { version = "0.16.1", features = ["iron"] }
// 清单 3-15
// multipart 文件上传器，位于 upload_svc/Cargo.toml
```

你会注意到，由于这个 `multipart` 上传器可以与各种 Web 框架一起使用，我们必须为 `iron` 启用相应的特性。现在特性已经启用，让我们看看如何解析和访问数据。

除了能够上传文件，第 4 点要求是将文件发送到 `retrieval_svc`。为此，我们将在清单 3-16 中添加 `reqwest` crate，它将允许我们从 `upload_svc` 向 `retrieval_svc` 发送 HTTP 请求，以将元数据存储到数据库中。

```
reqwest = {version =  "0.10.4", features = ["blocking", "json"] }
http = "0.2.0"
// 清单 3-16
// 用于发送 HTTP 请求的 crate，位于 upload_svc/Cargo.toml
```

至此，我们已经拥有了编码所需的所有 crate。由于这个功能可能从树莓派调用，我决定通过 `Iron` 让它成为一个更简单的 REST 请求。让我们从接收请求的 action 方法开始。清单 3-17 是 `upload` 函数，它接收提交给我们的两部分数据：

1.  设备 ID – 发出请求的树莓派的唯一标识符
2.  Multipart 文件 – 上传的视频或图像

```
use params::{Params, Value, Map};
const DEVICE_ID_FIELD: &str = "device_id";
pub fn upload(req: &mut Request, retrieval_svc_url: &str)
-> IronResult {
    use router::Router;
    let mut id: &str = req.extensions.get::().unwrap()
        .find(DEVICE_ID_FIELD).unwrap();
    let device_id = Uuid::parse_str(id).unwrap();
    info!("Upload for Device ID :: {}", device_id);
    save_multipart(req, retrieval_svc_url, device_id)
}
// 清单 3-17
// 路由映射到的上传请求处理函数，位于 src/actions/upload.rs
```

接下来，在清单 3-18 中，前面的函数将调用 `save_multipart`，该函数将获取请求并从中提取 multipart 请求的条目。一个请求可能包含多个条目；对我们来说，它只包含一个。

*   ➀ 我们将把文件保存在本地，而不是 S3 存储桶中。
*   ➁ 获取由中间件添加的条目。
*   ➂ 如果条目被成功处理并保存，则返回 OK。


### 文件上传处理流程详解

### 处理请求与解析数据

*   ➃ 如果条目无法保存，则返回 500 内部服务器错误。
*   ➄ 如果没有返回任何条目，则返回 401。

```rust
fn save_multipart(req: &mut Request, retrieval_svc_url: &str, device_id: Uuid)
-> IronResult{
if let Some(entries) = req.extensions.get::() {
debug!("{:?}", entries);
} else {
debug!("Not a multipart request");
}
// In case you want to eventually make the location S3
let location_type = LocationEnum::Local; ①
// Save the entries for multipart requests
if let Some(entries) = req.extensions.get::() { ②
debug!("-- Multi Part Requests");
match save_entries(&entries, retrieval_svc_url, location_type,
device_id) {
Ok(status) => { ③
info!("Succeeded : {:?}", status);
Ok(Response::with((status::Ok, "OK")))
},
Err(e) => { ④
error!("error saving the file {}", e);
Ok(Response::with(status::InternalServerError))
},
}
} else {
Ok(Response::with(status::NotFound)) ⑤
}
}
```

*清单 3-18：接收请求中条目的多部分处理函数，位于 `src/actions/upload.rs`*

`multipart` crate 是一个中间件，它将条目存储在 `req.extensions` 中。接下来在清单 3-19 中，`save_entries` 函数会遍历条目列表。此函数将遍历条目，允许我们解析多文件上传。

*   ➀ 遍历所有已上传的文件。
*   ➁ 获取此条目的文件名。
*   ➂ 接收条目的数据大小。
*   ➃ 检索数据对象本身，即 `SavedData` 引用。
*   ➄ 调用 `save_data_matcher` 并传入数据。

```rust
use std::path::PathBuf;
fn save_entries(entries: &Entries, retrieval_svc_url: &str,
location_type: LocationEnum, device_id: Uuid)
-> MyResult {
for (key, value) in &entries.fields { ①
// the file part will show up as "file" the others will be the field name
if key.as_ref().eq("file") {
info!("{} / {:?}", key, value);
for field in value {
let filename = &field.headers.filename; ②
let size = field.data.size(); ③
let data = &field.data; ④
save_data_matcher(data, filename, size,
retrieval_svc_url, &location_type,
device_id); ⑤
}
}
}
Ok(())
}
```

*清单 3-19：用于遍历和处理条目的多部分解析器，位于 `src/actions/upload.rs`*

要点 4 和 5 是此处需要注意的重要且独特的细节。`SavedData` 是一个枚举，包含三种不同的 `struct` 元组：

*   Text – 包含文件内容的字符串。
*   Byte – 包含二进制内容的 `Vec<u8>`。
*   File – 包含两个对象：一个 `PathBuf` 和一个以 `u64` 大小存储的其大小。

现在我们拥有了 `SaveData` 类型、文件名和位置；我们已准备好解析此文件并将其发送到检索服务。在清单 3-20 中，我们将调用 `save_data` 来本地保存数据，并在保存成功后调用 `send_to_retrieval_svc`。

```rust
fn save_data_matcher(data: &SavedData, filename: &Option,
size: u64, retrieval_svc_url: &str,
location_type: &LocationEnum, device_id: Uuid) {
let uuid = Uuid::new_v4();
debug!("File to save :: {:?} to {}", filename, uuid);
match save_data(&uuid, &data, &filename,uuid.to_hyphenated().to_string()) {
Ok((file_saved_name, file_meta_data)) => {
info!("Saved with MetaData :: {:?}", file_meta_data);
send_to_retrieval_svc(retrieval_svc_url, filename,  size,
location_type.clone(), file_saved_name,
uuid, file_meta_data, device_id);
}
Err(error) => {
error!("Encountered an error saving the data {}", error);
}
}
}
```

*清单 3-20：用于处理文件的匹配器*

我们在这里最初创建 UUID，是因为我们要将其用作文件名。虽然来自 Pi 的所有文件名都应该是唯一的，但我认为最好不要冒它们不是唯一的风险。因此，在清单 3-21 中，我们将调用 `save_data` 并将该 ID 作为 `file_id` 传递。

*   ➀ 处理常规文件。
*   ➁ 处理文本文件。
*   ➂ 处理字节数据。
*   ➃ 获取传入文件名的扩展名。

```rust
fn save_data(uuid: &Uuid, data: &SavedData, filename: &Option, file_id: String)
-> MyResult {
// Match and handle the type of data we have
match data {
SavedData::File(file, bytes) => { ①
info!("File data");
debug!("Move file :: {:?}", file);
save_file_to_file(uuid,
retrieve_path(),
get_extension_for_name(filename),&file_id, &file)
},
SavedData::Text(txt) => { ②
info!("Text data");
save_text_to_file(retrieve_path(), &file_id, &txt)
},
SavedData::Bytes(byes_data) => { ③
// Not tested yet
info!("Byte Data");
save_byte_to_file(retrieve_path(), &file_id, byes_data)
}
}
}
// Strips the extension from the back of a file name
fn get_extension_for_name(filename: &Option) -> String { ④
match filename {
Some(name) => {
let x: Vec = name.split(".").collect();
x.last().unwrap().to_string()
},
None => "unk".to_string()
}
}
```

*清单 3-21：处理各种 `SaveData` 枚举，位于 `src/actions/upload.rs`*

此函数检查数据是文件、文本还是字节。对于我们的用例，我们将仅完全支持文件类型的保存以进行完整的元数据解析；我们不会从字节或文本类型解析元数据。第四部分获取扩展名在我们解析文件数据时会变得更加明显。但在我们这样做之前，让我们快速了解一下如何解析文本和字节；我们不会经常使用它们，但了解它在其他用例中的工作原理是好的。各种保存函数将返回一个元组 `(`String`, `FileMetaData`)`。`string` 是文件在本地路径上的保存位置，第二部分是一个包含在清单 3-22 中定义的结构体的枚举。

```rust
pub mod image;
pub mod video;
use image::ImageMetaData;
use video::VideoMetaData;
#[derive(Debug)]
pub enum FileMetaData {
Image(ImageMetaData),
Video(VideoMetaData),
None
}
```

*清单 3-22：`FileMetaData` 枚举，位于 `src/parsers/mod.rs`*

此枚举包含已解析文件元数据的结构体。这允许返回包含文件的完整元数据；将为 `ImageMetaData` 和 `VideoMetaData` 解析的元数据；我们稍后会介绍它们的 `struct` 结构；现在，只需意识到这就是正在解析的内容。

```rust
// 参考函数 save_text_to_file 和 save_byte_to_file 如下。我们不会在解析和保存中使用它们，但供您自己使用，如果您需要从多部分解析字节或文本。
// [source,rust]
// include::../code/full_example_app/upload_svc/src/actions/upload.rs[tag=save_file2]
// 保存文本数据到文件的函数。
// 保存字节到文件的函数。
```


### 保存文件

在清单 3-23 中，我们将把上传的文件保存到文件系统中的特定位置。有趣的是，我们不需要做任何处理文件上传的事情；作为多部分过程的一部分，它已经将文件上传到了我们的文件系统，但它并不在永久位置，因此我们将使用之前检索到的信息，以 `<UUID>.<file_extension>` 的格式将其移动到新的位置。

*   ➀ 使用文件信息调用元数据解析器。
*   ➁ 检索元数据时，我们在结果对象中连同文件名一起返回它。
*   ➂ 如果无法解析元数据，则返回错误。
*   ➃ 根据扩展名返回 `FileType` 枚举。

```rust
fn save_file_to_file(uuid: &Uuid, path: String, extension: String, name: &String, file_path: &PathBuf) -> MyResult {
    use crate::errors::ErrorKind::NoMetaData;
    info!("Save to file {}, {}, {:?}", path, name, file_path);
    // 需要分两步进行，以便内存能保存更长时间
    //let file_name = format!("{}", name, extension);
    let path_to_save_name = format!("{}/{}.{}", path, name, extension);
    let path_to_save = Path::new(&path_to_save_name);
    info!("Save from : {:?} to {:?}", file_path, path_to_save);
    std::fs::copy(file_path, path_to_save)
        .chain_err(|| "unable to write to file")?;
    match parse_metadata(uuid, extension_type(extension), path_to_save.to_str().unwrap()) { // ①
        Ok(metadata) => Ok((name.clone(), metadata)), // ②
        Err(err) => Err(NoMetaData.into()) // ③
    }
}
fn extension_type(extension: String) -> FileType{ // ④
    debug!("Extension :: {}", extension);
    match extension.to_lowercase().as_str() {
        "tiff" => FileType::Image,
        "jpg" => FileType::Image,
        "jpeg" => FileType::Image,
        "mov" => FileType::Video,
        "mp4" => FileType::Video,
        "m4v" => FileType::Video,
        _ => FileType::Unknown
    }
}
```
**清单 3-23**
保存文件数据的函数，位于文件 `src/actions/upload.rs`

有更好的方法来确定文件类型，主要是通过读取文件头来判断它是否真的为某种特定类型。但在这个层级，我们将只强制执行扩展名正确的策略。

`FileType` 可以是三种类型之一：`Image`、`Video` 或 `Unknown`；前两种我们将执行解析。我们在清单 3-24 中定义了 `FileType`。

```rust
#[derive(Debug)]
enum FileType {
    Image,
    Video,
    Unknown
}
```
**清单 3-24**
文件类型的定义，位于文件 `src/actions/upload.rs`

下一步是解析元数据；我们需要的两个信息是要解析的文件路径和我们要对它运行的解析类型。扩展名方法帮助我们计算使用哪个解析器。另一个需要注意的项目是我们的错误。这是我们在 `errors.rs` 文件中作为 `error-chain` crate 的一部分定义的自定义错误。但现在我们准备好解析数据了。

### 创建元数据

在本章前面的部分，我们创建了解析元数据的代码；在这里，我们将只需要根据文件类型调用解析器。在清单 3-25 中，我们调用了解析器。

*   ➀ 导入要使用的解析器模块。
*   ➁ 为应用程序解析元数据。

```rust
use crate::parsers::image::parse as image_parse; // ①
use crate::parsers::video::parse as video_parse;
use crate::errors::ParseResult;
fn parse_metadata(uuid: &Uuid, file_type: FileType, path: &str) -> ParseResult {
    use crate::errors::ErrorKind::NoMatchingParser;
    info!("Parse Meta Data :: {:?}", file_type);
    match file_type {
        FileType::Image => Ok(FileMetaData::Image(image_parse(uuid.clone(), path)?)), // ②
        FileType::Video => Ok(FileMetaData::Video(video_parse(uuid.clone(), path)?)),
        // 理论上，我们可以尝试看看视频或图像解析器是否能解析这个文件
        // 因为它可能只是扩展名错误，但文件头是正确的
        FileType::Unknown => Err(NoMatchingParser.into())
    }
}
```
**清单 3-25**
在其他模块中调用我们的解析器，位于文件 `src/actions/upload.rs`

至此，通过我们介绍的所有方法，我们的文件已存储在文件系统上，并且我们已经为其创建了元数据。剩下要做的就是创建一个对象发送到检索服务。

### 上传文件

如果你还记得清单 3-20，我们提到会回到 `send_to_retrieval_svc`；那么现在文件已存储，元数据已解析，这些函数将返回，并且只要它们成功，我们就会调用 `send_to_retrieval_svc`。

我们将获取之前创建的元数据，并将其转换为一个 `FileUpload` 结构体，然后将其发送到 `retrieval_svc`。`FileUpload` 的定义在清单 3-26 中。

```rust
// Mimics the Enums in Retrieval Svc
#[derive(Deserialize, Serialize, Debug, Clone)]
pub enum MediaEnum {
    Image,
    Video,
    Unknown,
}
#[derive(Deserialize, Serialize, Debug, Clone)]
pub enum LocationEnum {
    S3,
    Local
}
#[derive(Deserialize, Serialize, Debug)]
struct FileUpload {
    id: Uuid,
    name: String,
    media_type: MediaEnum,
    location: String,
    location_type: LocationEnum,
    size: u64,
    image_data: Option<ImageMetaData>,
    video_data: Option<VideoMetaData>,
    device_id: Uuid
}
```
**清单 3-26**
我们将发送到检索服务的数据结构体

这个结构体包含了检索服务所需文件的所有部分。其中许多是在第 2 章中创建的；对我们来说，位置和 UUID 将是相同的，但如果需要，我们总是可以更改它们。但其他重要的方面包括我们解析器中创建的可选的 `ImageMetaData` 和 `VideoMetaData`。

### 发送数据到检索服务

现在，让我们按照清单[3-27]中的步骤创建结构体并通过 HTTP 请求发送数据。

*   ➀ 以安全的方式获取文件名；如果没有，则使用`none`。
*   ➁ 将 UUID 附加到下载位置字符串。这样，我们决定了检索它的 URL，而不是由检索服务来决定。
*   ➂ 根据大小、名称和位置创建`FileUpload`结构体，并根据我们提供的是图像还是视频数据进行调整。
*   ➃ URL 允许根据环境不同而区分，但相对端点将保持不变，因此添加该端点并创建一个可调用的 URL。
*   ➄ 使用`reqwest Client`创建 URL 请求。
*   ➅ 在我们的例子中，我们调用的是`put`；这也可以是`get`、`post`或`delete`，具体取决于我们希望使用的请求方法。
*   ➆ `.json`告诉`Client`我们正在发送一个要转换为 JSON 的`struct`。这也是为什么我们所有的结构体都实现了`Serialize`和`Deserialize`，以便它们可以被转换为 JSON。

```rust
use reqwest::blocking::Client;
use http::status::StatusCode;
///
/// 发送元数据到检索数据服务。
///
fn send_to_retrieval_svc(url: &str, filename: &Option, size: u64,
location_type: LocationEnum,
file_saved_name: String, uuid: Uuid,
file_meta_data: FileMetaData,
device_id: Uuid) -> MyResult {
let name = filename.to_owned().unwrap_or("none".to_string()); ①
let location = format!("/api/media/add/{}", file_saved_name); ②
let file_upload = match file_meta_data { ③
FileMetaData::Image(image) => FileUpload::new_image(uuid,
name, location, location_type, size, image, device_id),
FileMetaData::Video(video) => FileUpload::new_video(uuid,
name, location, location_type, size, video, device_id),
_ => FileUpload::new(uuid, name, location, location_type, size, device_id)
};
// 创建 URL
let mut add_media = url.to_owned(); ④
add_media.push_str(&ADD_MEDIA_DATA);
info!("Send HTTP Request {}", url);
info!("Sending Data :: {:?}", file_upload);
send_json(add_media.as_str(), file_upload)
}
fn send_json(add_media: &str, file_upload: FileUpload) -> MyResult {
let c = Client::new() ⑤
.put(add_media) ⑥
.json(&file_upload) ⑦
.send();
match c {
Ok(response) => {
// TODO : 这也可能对 500 错误返回成功
// TODO: 检查状态码并重试？或者记录错误。
info!("Put successfully sent: {}", response.status());
Ok(response.status())
},
Err(error) => {
error!("Error sending : {:?} : error:: {:?}", add_media, error);
Err(Http.into())
},
}
}
```
清单 3-27
创建结构体并发送 HTTP 请求

以上就是我们为上传服务处理文件的最后一步。从那里，文件被发送到检索服务进行处理。但现在，我们已经完成了本章的所有更新，这些是检索服务工作所必需的。

### 存储元数据

至此，我们刚刚创建了将文件元数据发送到检索服务的服务，并且根据上一章的内容，我们已经准备好了接受`media_data`的动作。我们也有基本的数据库就位，其中包含了位置、名称和文件。我们可以开始工作，并且至少可以跳过创建动作的基础部分。我们将专注于缺少的部分，即：

1.  更新数据库以包含元数据。
2.  更新`structs`以反映新数据。
3.  将传入的 JSON 解析为新的结构。
4.  将数据保存到数据库。

首先，我们看看需要引入哪些 crate 来帮助完成这些步骤。我们需要引入的两个 crate 用于解析和存储 GIS 数据，以及将传入的 JSON 转换为`struct`。在清单[3-28]中，我们引入了`bodyparser`；这将使我们能够获取完整的请求体并将其转换为字符串、JSON 或`struct`。在这里，我们仅将其用于将请求体转换为`struct`。

```
persistent = "0.4.0"
bodyparser = "0.8.0"
```
清单 3-28
用于转换请求体的 bodyparser

此外，正如我们之前提到的，我们需要在数据库中存储 GIS 数据。这是我们必须要使用的一种特殊列类型；幸运的是，有一个 crate 封装了它，使其对终端用户相当透明。在清单[3-29]中，我们将添加`diesel-geography` crate。

```
diesel-geography =  { version = "0.2.0", features = ["serde"] }
```
清单 3-29
用于与 serde 解析协同工作的 diesel 地理类型 crate

让我们继续；既然我们已经安装了这些 crate，我们将开始解决每个功能。

#### 更新数据库

我们已经在前面的章节中创建了`media_data`表；现在我们需要为图像和视频添加元数据。其结构将反映我们在上一节中为`structs`使用的结构。我们将从在清单[3-30]中定义`video_data`开始。

```sql
CREATE TABLE video_metadatas (
id SERIAL PRIMARY KEY,
video_duration numeric null,
video_width numeric null,
video_height numeric null,
video_codec varchar null,
audio_track_id numeric null,
audio_codec varchar null,
media_item_id UUID NOT NULL references media_datas(id),
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
)
```
清单 3-30
视频元数据的迁移脚本

这包含了我们用于定义视频的所有字段；让我们继续看图像数据，注意清单[3-31]中的一个重要区别。

*   ➀ 用于定义端点的地理类型。

```sql
CREATE TABLE image_metadatas (
id SERIAL PRIMARY KEY,
exif_version decimal null,
x_pixel_dimension int null,
y_pixel_dimension int null,
x_resolution int null,
y_resolution int null,
date_of_image timestamp null,
flash boolean null,
make varchar null,
model varchar null,
exposure_time varchar null,
f_number varchar null,
aperture_value numeric null,
location geography(point, 4326) not null, ①
altitude numeric null,
speed numeric null,
media_item_id UUID NOT NULL references media_datas(id),
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
)
```
清单 3-31
图像元数据的迁移脚本

在这里，你看到使用了`geography`类型；如果你检查数据库表，还会注意到有一个`spatial_ref_sys`表，这是我们初始化数据库时创建的。这个表包含了超过 3000 个已知的空间参考系。


#### 更新结构体

接下来，我们来创建与已创建的视频和图像数据库表相对应的 `struct`。在代码清单 3-32 中，我们创建了额外的结构体。

*   ➀ 使用了 `diesel-geography` crate 中的 `GeogPoint`。
*   ➁ `Image` 元数据结构体。
*   ➂ `GeogPoint` 是我们的经纬度位置。
*   ➃ `Video` 元数据结构体。

```
use crate::database::schema::image_metadatas;
use crate::database::schema::video_metadatas;
use crate::models::media_data::NewMediaData;
use diesel_geography::types::GeogPoint; ①
use bigdecimal::BigDecimal;
//use chrono::{Utc, DateTime as DT};
//#[derive(Debug, Deserialize, Clone)]
#[derive(Insertable, Associations, Debug, Deserialize, Clone)]
#[belongs_to(NewMediaData, foreign_key="media_item_id")]
#[table_name="image_metadatas"]
pub struct Image { ②
//    pub id: i32,
exif_version: Option<String>,
x_pixel_dimension: Option<i32>,
y_pixel_dimension: Option<i32>,
x_resolution: Option<BigDecimal>,
y_resolution: Option<BigDecimal>,
// uses RFC3339 out of the box
//https://serde.rs/custom-date-format.html
//#[serde(with = "my_date_format")]
date_of_image: Option<String>,
flash: Option<bool>,
make: Option<String>,
model: Option<String>,
exposure_time: Option<BigDecimal>,
f_number: Option<BigDecimal>,
aperture_value: Option<BigDecimal>,
location: Option<GeogPoint>, ③
altitude: Option<BigDecimal>,
speed: Option<BigDecimal>,
media_item_id: Uuid
}
// #[derive(Debug, Deserialize, Clone)]
//#[derive(Insertable, Queryable, Debug, Deserialize, Clone)]
#[derive(Insertable, Associations, Debug, Deserialize, Clone)]
#[belongs_to(NewMediaData, foreign_key="media_item_id")]
#[table_name="video_metadatas"]
pub struct Video { ④
video_duration: Option<i32>,
video_width: Option<i32>,
video_height: Option<i32>,
video_codec: Option<String>,
audio_track_id: Option<String>,
audio_codec: Option<String>,
media_item_id: Uuid
}
代码清单 3-32
`Image` 和 `Video` 的额外结构体
```

现在我们已经创建了额外的结构体，让我们看看代码清单 3-33 中的父级 `struct`。

```
use crate::models::metadata::{Image,Video};
use crate::database::schema::image_metadatas;
// NewMediaData 必须具有 Deserialize/clone 才能与 bodyparser 配合工作
// #[derive(Debug, Deserialize, Clone)]
#[derive(Insertable, Debug, Deserialize, Clone)]
#[table_name="media_datas"]
pub struct NewMediaData{
pub id: Uuid,
pub name: String,
pub note: Option<String>,
pub media_type: MediaEnum,
pub location: String,
pub location_type: LocationEnum,
pub size: i32,
pub device_id: Uuid
}
代码清单 3-33
`NewMediaData` 结构体
```

#### 解析传入数据

现在让我们回到处理函数，解析从请求传入的数据，并创建一个我们可以持久化到数据库的 `NewMediaData` 结构体。幸运的是，解析请求体非常简单。在代码清单 3-34 中，我们展示了该处理函数。

*   ➀ 在 `bodyparser` 中，我们传入希望传入的请求体构建的 `struct`。
*   ➁ 现在调用 `media_data` 上的 `add` 函数，并传入数据库连接。

```
pub fn add(req: &mut Request) -> IronResult<Response> {
info!("-- add media data --");
let json_body = req.get::<Json>();
info!(">>>> JSON ::: {:?}", json_body);
let struct_body = req.get::<BodyParser<NewMediaData>>(); ①
match struct_body {
Ok(Some(media_data)) => {
info!("Parsed body:\n{:?}", media_data);
media_data.save(&req.db_conn()); ②
Ok(Response::with((status::Ok, "OK"))
},
Ok(None) => {
warn!("No body");
Ok(Response::with(status::BadRequest))
},
Err(err) => {
error!("Error parsing meta data :: {:?}", err);
Ok(Response::with(status::InternalServerError))
}
}
}
代码清单 3-34
带有额外字段的 `NewMediaData` 结构体
```

#### 保存数据

最后一步是保存数据；我们已经完成了调用，但我们需要为媒体数据添加实现以保存数据。在代码清单 3-35 中，我们保存了该实现。

```
impl NewMediaData {
// 添加 self: &Self 使其成为方法而非关联函数
// https://doc.rust-lang.org/reference/items/associated-items.html
pub fn add(self: &Self, conn: &PgPooled) {
use diesel::insert_into;
use diesel::RunQueryDsl;
insert_into(media_datas)
.values(self)
//.get_result(&*conn)
.execute(&*conn)
.expect("Insertion of new media error");
}
}
代码清单 3-35
在 `NewMediaData` 上用于保存数据的 `impl`
```

### 总结

本章重点介绍了我们应用程序的一个核心部分：视频和图像数据的上传与解析。我们实际上要到第 11 章才会上传图像，但这使我们能够接收和处理图像，并让两个微服务相互通信。所有这些技术在实际应用中也都是可用的。虽然我们这里没有涉及，但结合你在第 4 章学到的内容，你可以使用元数据来进行更复杂的 `GraphQL` 查询。

脚注 1

