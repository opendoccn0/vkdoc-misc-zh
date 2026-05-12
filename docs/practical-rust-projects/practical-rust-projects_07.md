# 7. 构建游戏

电子游戏的发展历程早已超越了早期的实现。红白机上的《*超级马里奥兄弟*》运行在主频为 1.79 MHz 的 8 位 CPU 上，游戏本身大小约为 31 KB。如今，你可以轻松拥有一台配备 8 核中央处理器（CPU）、主频 3-5 GHz 的游戏电脑，游戏大小也达到了 50-70 GB。这意味着计算能力提升了数千倍，存储空间更是扩大了数百万倍。游戏也变得越来越复杂，因此游戏程序员的生活也比以前更加艰难。

Rust 是构建游戏的绝佳候选语言。其底层的内存安全保证和卓越的性能，使其成为构建健壮且高性能的游戏引擎和游戏的理想选择。同时，其高级语法允许你以简洁和模块化的方式编写游戏逻辑。

尽管生态系统仍处于非常早期的发展阶段，但已经有一些用 Rust 构建的精美游戏。也有一些游戏引擎，我们将在最后一节讨论。我们将使用 Bevy 游戏引擎来演示如何用 Rust 构建游戏。该项目仍在积极开发中，因此代码和文档变化很快。我们将使用当前的稳定版本 0.9.1。

## 7.1 我们将构建什么？

回到 Flash 游戏仍然流行的年代，有一款来自日本的非常简单但令人上瘾的游戏，叫做《*皮卡丘排球*》。游戏中有两只皮卡丘（一个《*宝可梦*》角色）在打沙滩排球。你可以与电脑对战，也可以使用同一键盘与他人竞技。我们将通过重新创建（该游戏的子集）来重温怀旧之情。

该游戏将具有以下功能：

*   这将是一个 2D 游戏，左边有一名玩家（一只猫），右边有一名玩家。
*   `WASD` 键控制左边玩家的移动，方向键控制右边玩家。
*   一个球将从中间发出，每个玩家必须用头和身体将球弹回给对方。
*   球将在重力影响下弹跳和下落。
*   当球落在对手一侧的地面时，你得分。
*   游戏将包含音乐和音效。

## 7.2 Bevy 与实体组件系统模式

Bevy 是一个基于实体组件系统（ECS）模式构建的游戏引擎。ECS 是游戏引擎设计中的一种架构模式。ECS 的核心思想是促进组合优于继承，同时优化内存访问顺序以提升性能。举例来说，想象一个角色扮演游戏（RPG）。在游戏中，我们有一个玩家、一些怪物和一些可破坏的树木。玩家和怪物可以移动和攻击，我们还需要追踪它们的位置和生命值。当怪物碰到玩家时，我们需要减少玩家的生命值，因此我们也需要追踪碰撞。

首先，我们有实体。实体是游戏中的对象，如玩家、怪物和树木。将所有实体的所有方面都实现在一段代码中会很快变得难以管理。相反，我们将每个方面分离成组件，我们可以将组件附加到实体上，通过组件的集合来组合游戏对象。例如，我们可以创建以下组件：

*   `Attack`：攻击力和攻击范围
*   `Transform`：追踪位置、方向和缩放
*   `Collision`：检测碰撞
*   `Health`：追踪生命值和死亡

那么我们的实体可以组合如下：

*   玩家：`Attack` + `Transform` + `Collision` + `Health`
*   怪物：`Attack` + `Transform` + `Collision` + `Health`
*   树木：`Transform` + `Collision`^(¹⁵²)

最后，为了让游戏动起来，我们实现系统来更新每个组件。一个系统负责游戏的一个方面。例如，我们可以有如下系统：

*   `Movement`：移动实体并更新它们的变换。例如，怪物会自动移动。
*   `Input`：获取用户输入，更新玩家位置并执行攻击。
*   `Collision`：检查碰撞，阻止实体相互穿越；也可能造成伤害。
*   `Attack`：当攻击发生时，根据攻击者的攻击力减少受害者的生命值。对于树木，被攻击时摧毁它。

系统可以基于单个组件，但更常见的是处理组件之间的交互。例如，碰撞系统需要查看实体的变换组件来确定组件何时碰撞，并且可能需要访问每个实体的生命值组件来处理碰撞造成的任何伤害。

使用这种架构，我们可以使代码更清晰、更有结构，帮助我们构建非常复杂的游戏。创建一个新的新奇实体通常很简单，只需为其快速组合一组已经处理了所需行为的组件即可。如果需要新的行为，可以为该实体创建一个新组件，并在将来其他新实体使用相同行为时重用。就像在任何形式的编程中一样，这需要你决定组件将更专门化还是更通用。对于简单的项目，专门的组件和一些重复是可以接受的，但随着项目规模的扩大，使用通用组件并简单地改变它们的组合方式会更简单。

![](img/484794_2_En_7_Fig1_HTML.jpg)

一张图表展示了一个包含 3 个实体的面向对象游戏设计系统。1\. 玩家 1 和 2，每个都包含 `Attack`、`Transform`、`Collision` 和 `Health`。2\. 怪物 1 和 2，每个都包含 `Attack`、`Transform`、`Collision` 和 `Health`。3\. 树 1 和 2，每个都包含 `Transform` 和 `Collision`。

**图 7-1** 带有状态封装的面向对象风格游戏设计




实体组件系统虽然有利于轻松组合基础组件，但也能带来巨大的性能提升。在 Rust 中，你可以不采用实体组件系统，而是通过为游戏中每种实体类型创建新结构体，并基于底层实体的能力在这些结构体上实现 trait，来采用组合导向的方法。然后你可以存储这些实体并对它们进行操作。你可能需要编写更多样板代码来连接每种实体类型（或使用一些宏），但你仍然可以创建一个简单的基于组合的系统。然而，每个单独的实体（比如玩家或怪物）在内存中可能会占用很大空间，因为它们会将所有信息存储在单个结构体中，看起来就像面向对象范式中的封装对象（图 7-1）。现在，想象一下只为了计算碰撞而遍历所有这些对象：你只关心每个对象的大小和位置，但所有其他信息（如生命值、精灵渲染等）都不会被用到。现代处理器在顺序访问内存时速度非常快，而任何实体中多余的组件只会占用你关心的数据之间的空间。如果你的实体包含指向其他数据的指针（如 `Box` 或 `Vec`），问题会更严重，因为这些数据存储在堆中的其他位置，会破坏顺序访问模式。

![](img/484794_2_En_7_Fig2_HTML.jpg)

一个实体组件系统的图表，分为三行，每行包含玩家 1、玩家 2、怪物 1、树 1 等的 ID，以及变换、碰撞和生命值等组件。

**图 7-2** – 具有高效内存访问的实体组件设计

许多游戏开发者逐渐意识到，在遍历游戏中的实体时，他们只关心实体组件的一小部分（例如变换和大小）来计算碰撞。如果能够只将通常一起使用的内容打包在一起，现代处理器就能更轻松地快速加载所有数据。这正是实体组件系统的优势所在。在内部，大多数实体组件系统为每种组件类型维护一个等效的 `Vec`，例如 `Vec<Transform>` 或 `Vec<Collision>`（图 7-2）。由于 `Vec` 在内存中顺序存储其元素，因此可以高效地访问特定类型组件的所有实例，而不会被其他数据干扰。每个组件都有一个 `id` 来标识该组件所属的实体，除此之外只存储与组件相关的信息。这些组件通常被设计为不包含指向其他数据的指针，以便该组件的所有数据立即在相邻内存中可用，而不是位于堆中的其他位置。在此示例中，可以通过迭代 `Vec<Transform>` 和 `Vec<Hitbox>` 组件列表来快速计算碰撞，而无需获取其他内存。可以创建不同的系统，分别处理不同的组件子集，最终形成一种经过精细调整的程序架构，能够在现代处理器架构上极快地运行。

现在你已经了解了实体组件系统的基础知识，是时候开始编写你的游戏了。

## 7.3 创建 Bevy 项目

在编写任何 Bevy 代码之前，我们需要安装一些依赖。Bevy 依赖一些系统库来处理声音、字体渲染、XML 解析等功能。因此，我们需要先安装这些系统依赖。在 Ubuntu 上，我们可以运行以下命令来安装所有这些依赖：

```
$ sudo apt install g++ \
pkg-config \
libx11-dev \
libasound2-dev \
libudev-dev
```

然后我们可以创建一个项目并添加 Bevy：

```
$ cargo new cat_volleyball
$ cd cat_volleyball
$ cargo add bevy
```

你的 `Cargo.toml` 文件应该类似清单 7-1。

```
[package]
name = "cat_volleyball"
#### ...
[dependencies]
bevy = "0.10.1"
```

**清单 7-1** – Bevy 项目的 `Cargo.toml`

现在你可以更新你的 `main.rs`，使其匹配清单 7-2。如果你使用 `cargo run` 运行项目，应该会弹出一个空白窗口。这是 Bevy 项目的标准骨架，如果你运行该应用，应该会看到一个黑色的空白窗口弹出，如图 7-3 所示。

```
use bevy::prelude::*;
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .run();
}
```

**清单 7-2** – 一个简单的 Bevy 骨架项目示例

你的 `src/main.rs`（清单 7-2）文件看起来可能内容不多（一个空白窗口没什么好看的），只添加了插件组 `DefaultPlugins`。然而，这个默认组包含许多重要的插件，负责创建这个窗口并在主游戏中执行各种操作。在许多其他框架中，要达到这个阶段可能需要更多的工作量。这些组件包括日志记录、时间追踪、变换（位置、方向和缩放）、窗口、用户输入和调试。你可以查看 Bevy 源码以了解默认插件列表的完整细节。

![](img/484794_2_En_7_Fig3_HTML.jpg)

一张应用程序截图，显示了一个深色阴影的空白窗口。右上角有最小化、最大化和关闭按钮。

**图 7-3** – 使用默认插件的应用程序

我们将使用组件和系统的组合来定义游戏。每个组件是一个结构体，可以包含一些信息，而系统是一个函数，将在某些组件子集上运行。任何系统所使用的特定子集由系统函数参数中定义的查询决定。这些查询仅提取该系统所需的组件。在进行一些初始自定义后，我们将开始添加系统。



### 透过相机看世界

尽管游戏引擎会为我们创建虚拟世界，但它并不知道应该将世界的哪一部分显示在屏幕上。因此，我们需要创建一个“相机”，它告诉引擎哪部分世界应该被显示以及从哪个角度进行显示。

![](img/484794_2_En_7_Fig4_HTML.jpg)

一张 3D 示意图。一个矩形被分成四个象限。相机位于矩形的中心，坐标为 `x = 竞技场宽度 / 2`，`y = 竞技场高度 / 2`，以及 `z = 1`。

**图 7-4** 相机位置

我们游戏中的坐标将以像素为单位，游戏竞技场将位于 xy 平面上，范围从 `(0,0)` 到 `(200,200)`。^(155) 由于我们创建的是一个 2D 游戏，相机的默认方向是可接受的，我们只需要决定将其居中于何处，以及窗口的大小。我们设定 `ARENA_WIDTH: f32 = 200.0` 和 `ARENA_HEIGHT: f32 = 200.0`。^(156) 相机本身居中于竞技场中央，位于画布上方一个单位高度处，坐标为 `(ARENA_WIDTH/2.0, ARENA_HEIGHT/2.0, 1.0)`，其观察窗口大小适配整个竞技场（图 7-4）。我们可以将生成相机的命令放在一个 `setup` 函数中，该函数将包含我们游戏所有的初始设置代码。

`setup` 函数将生成一个相机包，这是我们要添加到应用中的第一个实体。Bevy 使用包（bundle）作为一种简单的方式来创建包含所有合适组件的通用实体。你也可以直接从基础元组组件或基础组件与包的混合体中创建实体，我们将在下一节中这样做。为了指示 Bevy 在加载时调用 `setup` 函数，我们使用 `add_startup_system` 方法将其添加到应用中（清单 7-3）。为了确认我们的相机工作正常，我们可以使用应用上的 `insert_resource` 方法来更改相机的颜色。在清单 7-3 的示例代码中，我们将颜色保留为黑色（红色、绿色和蓝色值均为 `0.0`），但你可以更改这些值并重新运行应用，以观察背景反映新的颜色。

请注意，在生成相机时，我们向 `Camera2dBundle` 显式提供了 `Transform` 组件，而将所有其他组件保留为默认值。这是 Bevy 中的一种常见模式，它使我们能够避免为实体的每个组件指定每个细节，而是仅指定与某些通用默认值不同的组件。

```rust
use bevy::prelude::*;

const ARENA_WIDTH: f32 = 200.0;
const ARENA_HEIGHT: f32 = 200.0;

fn setup(mut commands: Commands) {
    commands.spawn(Camera2dBundle {
        transform: Transform::from_xyz(
            ARENA_WIDTH / 2.0,
            ARENA_HEIGHT / 2.0,
            1.0,
        ),
        ..default()
    });
}

fn main() {
    App::new()
        // 设置全局默认值
        .add_plugins(DefaultPlugins.set(WindowPlugin {
            primary_window: Some(Window {
                title: "猫排球".into(),
                resolution: (ARENA_WIDTH, ARENA_HEIGHT).into(),
                ..default()
            }),
            ..default()
        }))
        .insert_resource(ClearColor(Color::rgb(0.0, 0.0, 0.0)))
        .add_startup_system(setup)
        .run();
}
```

**清单 7-3** 初始化相机

### 添加猫咪

接下来，我们将为游戏添加一些移动部件，首先从代表玩家的猫咪开始。首先，创建一个名为 `assets` 的顶级文件夹，这是 Bevy 用于存储游戏资源（如精灵图、音效、纹理和其他游戏数据）的默认目录。在此文件夹中，你可以创建另一个 `textures` 文件夹，用于保存 `cat-sprite.png` 文件，该文件包含我们的玩家猫咪精灵图（图 7-5）。

![](img/484794_2_En_7_Fig5_HTML.jpg)

一张截图，展示了一只站立的猫咪，尾巴指向左边，用键盘符号绘制而成。

**图 7-5** `cat-sprite.png`

```rust
// ...
const PLAYER_HEIGHT: f32 = 32.0;
const PLAYER_WIDTH: f32 = 22.0;
// ...

#[derive(Copy, Clone)]
enum Side {
    Left,
    Right,
}

#[derive(Component)]
struct Player {
    side: Side,
}

fn initialize_player(
    commands: &mut Commands,
    cat_sprite: Handle<Image>,
    side: Side,
    x: f32,
    y: f32,
) {
    commands.spawn((
        Player { side },
        SpriteBundle {
            texture: cat_sprite,
            transform: Transform::from_xyz(x, y, 0.0),
            ..default()
        },
    ));
}

fn setup(mut commands: Commands, asset_server: Res<AssetServer>) {
    //...
    let cat_sprite = asset_server.load("textures/cat-sprite.png");
    initialize_player(
        &mut commands,
        cat_sprite.clone(),
        Side::Left,
        PLAYER_WIDTH / 2.0,
        PLAYER_HEIGHT / 2.0,
    );
    initialize_player(
        &mut commands,
        cat_sprite.clone(),
        Side::Right,
        ARENA_WIDTH - PLAYER_WIDTH / 2.0,
        PLAYER_HEIGHT / 2.0,
    );
}
// ...
```

**清单 7-4** 初始化相机

你可以在清单 7-4 中看到初始化玩家的代码。我们将首先定义自己的新组件 `Player`，它将包含一个字段 `Side`。这个字段让你能够区分两个玩家。我们想要初始化一个左边玩家和一个右边玩家，因此我们编写了一个初始化函数，然后在之前编写的 `setup` 函数中调用该函数。在初始化函数中，我们将玩家生成为一个元组，包含一个 `Player` 组件和一个 `SpriteBundle`，后者与之前的相机包类似，实际上是一组多个其他组件。我们可以使用 `SpriteBundle` 中的大部分默认组件，但需要提供特定的玩家精灵图以及玩家起始位置的自定义变换。

我们需要仔细考虑应该将新玩家放置在哪里。我们将玩家放置在竞技场的两侧，如图 7-6 和图 7-7 所示。如果我们将两个玩家定位在 `(0.0, 0.0)` 和 `(ARENA_WIDTH, 0.0)`，你会看到它们恰好居中在竞技场的角上，每个玩家只有四分之一可见。我们需要进行一些计算，以遵循图示并偏移玩家的中心，使得完整的精灵图出现在每个角。将每个玩家的宽度和高度偏移一半，就可以得到正确的坐标对：左边玩家为 `(PLAYER_WIDTH/2.0, PLAYER_HEIGHT/2.0)`，右边玩家为 `(ARENA_WIDTH - PLAYER_WIDTH/2.0, PLAYER_HEIGHT/2.0)`。

![](img/484794_2_En_7_Fig7_HTML.jpg)

一张示意图，表示玩家位置，由游戏区域右侧的一个猫咪精灵图图像指示，游戏区域由一个正方形指示。

**图 7-7** 右边玩家位置

![](img/484794_2_En_7_Fig6_HTML.jpg)

一张示意图，表示玩家位置，由游戏区域左侧的一个猫咪精灵图示意图指示，游戏区域由一个正方形指示。

**图 7-6** 左边玩家位置



要加载单个精灵，我们需要访问资源服务器（asset server）。资源服务器是 Bevy 中的众多**资源**（resource）之一。资源是一个全局位置，为整个 Bevy 应用提供对某些信息或服务的访问。除了使用预制的 Bevy 资源，你也可以创建自己的资源。资源服务器作为一个单一位置，用于存储像精灵这样的已加载资源，使其可以被多个组件轻松检索和使用，而无需多次加载到内存中。你可以通过向`setup`系统函数添加一个新参数来引入资源服务器：`asset_server: Res<AssetServer>`。通常，所有 Bevy 系统函数都按照这种方式工作；各种用于检索资源、实体、组件和其他功能的参数可以直接添加到函数接口中，Bevy 会自动在内部连接代码。注意，添加的参数类型为`Res<AssetServer>`。`Res`包装器充当对资源服务器的引用，而无需传递整个资源；它实现了`Deref` trait，可用于调用资源服务器上的方法。我们调用`.load()`方法来加载一个精灵文件，并返回一个`Handle<Image>`给加载的精灵。`Handle`同样充当引用，因此可以轻松克隆，而无需创建底层精灵的副本。这些句柄可用于使用每个玩家使用的精灵来初始化`SpriteBundle`组件。

此时，你应该能够运行程序，并在底部两个角落看到每个玩家的猫（图 7-8）。它们暂时还不会做任何事情，我们还有很长的路要走。然而，在开始添加移动之前，我们应该花些时间让精灵加载和管理变得更简单。

## 7.6 加载精灵表

通常，为屏幕上每个事物使用单独的图像对于游戏来说效率太低，因为图像（纹理）需要加载到图形处理单元（GPU）中，这会产生很高的开销。我们通常将所有图像（或部分相关图像）聚合到一张称为“精灵表”（spritesheet）的大图片中。然后，我们为每个项目从大图像中“裁剪”出一小块区域。这样，我们减少了总加载时间，并允许 GPU 更高效地处理图像。我们将把所有要使用的精灵收集到一张精灵表中（图 7-9），其中包括一个用于右侧玩家的镜像猫和稍后要用到的球。额外好处是，我们可以添加一个面朝相反方向的第二个猫精灵，这样每个玩家都有了不同的头像（并且排球游戏实际上让玩家彼此面对面）。

我们需要回过头来重构玩家显示代码，以加载和处理精灵表；更改如列表 7-5 所示。

![](img/484794_2_En_7_Fig8_HTML.jpg)

一张标题为“Cat Volleyball”的应用截图，显示一个深色阴影的空白窗口。在底部左右角显示小猫精灵图像。两只猫的尾巴都指向左侧。

图 7-8 竞技场中的玩家猫；请注意，由于窗口可能更大，你的应用中的尺寸可能不同

![](img/484794_2_En_7_Fig9_HTML.jpg)

一张截图描绘了两个镜像的猫精灵图像，分别表示左右玩家，猫的尾巴指向相反方向。

图 7-9 更新后的 spritesheet.png

```
// ...
fn initialize_player(
    commands: &mut Commands,
    atlas: Handle<TextureAtlas>,
    cat_sprite: usize,
    side: Side,
    x: f32,
    y: f32,
) {
    commands.spawn((
        Player { side },
        SpriteSheetBundle {
            sprite: TextureAtlasSprite::new(cat_sprite),
            texture_atlas: atlas,
            transform: Transform::from_xyz(x, y, 0.0),
            ..default()
        },
    ));
}

fn setup(
    mut commands: Commands,
    asset_server: Res<AssetServer>,
    mut texture_atlases: ResMut<Assets<TextureAtlas>>,
) {
    let spritesheet = asset_server.load(
        "textures/spritesheet.png");
    let mut sprite_atlas = TextureAtlas::new_empty(
        spritesheet,
        Vec2::new(58.0, 34.0));
    let left_cat_corner = Vec2::new(11.0, 1.0);
    let right_cat_corner = Vec2::new(35.0, 1.0);
    let cat_size = Vec2::new(22.0, 32.0);

    let left_cat_index = sprite_atlas.add_texture(
        Rect::from_corners(
            left_cat_corner,
            left_cat_corner + cat_size,
        )
    );
    let right_cat_index = sprite_atlas.add_texture(
        Rect::from_corners(
            right_cat_corner,
            right_cat_corner + cat_size,
        )
    );

    let texture_atlas_handle = texture_atlases.add(sprite_atlas);

    commands.spawn(Camera2dBundle {
        transform: Transform::from_xyz(
            ARENA_WIDTH/2.0,
            ARENA_HEIGHT/2.0,1.0),
        ..default()
    });

    initialize_player(
        &mut commands,
        texture_atlas_handle.clone(),
        left_cat_index,
        Side::Left,
        PLAYER_WIDTH / 2.0,
        PLAYER_HEIGHT / 2.0,
    );
    initialize_player(
        &mut commands,
        texture_atlas_handle,
        right_cat_index,
        Side::Right,
        ARENA_WIDTH - PLAYER_WIDTH / 2.0,
        PLAYER_HEIGHT / 2.0,
    );
}
// ...
列表 7-5 加载精灵表的代码
```

我们更新初始化每个玩家的代码，使其接收一个对`TextureAtlas`的句柄，而不是对`Image`的句柄，并额外添加一个索引，用于指向图集中的所需纹理。我们用`SpriteSheetBundle`替换了`SpriteBundle`，该包接收图集以及来自索引的纹理图集精灵。除此之外，玩家初始化保持不变。

在`setup`函数中，我们更新了参数，以提供对`TextureAtlas`资源的可变引用。`TextureAtlas`是一个单一位置，我们可以在此存储整个程序中的所有纹理图集。我们像加载其他任何图像一样，将精灵表加载到资源服务器中，然后根据该图像及其总尺寸创建一个新的纹理图集。要从图集中获取单个精灵，我们生成包含每个精灵的矩形坐标（这些矩形由精灵表上左上角和右下角的像素点定义）。注意，对于图像，坐标`(0,0)`位于左上角。在添加纹理并接收到这些纹理在图集中的索引后，我们将新图集添加到更大的图集集合中，并得到一个指向该资源的句柄，该句柄可以传递给玩家初始化函数。额外好处是，现在右侧的猫玩家面向其对手（图 7-10）。

![](img/484794_2_En_7_Fig10_HTML.jpg)

一张标题为“Cat Volleyball”的应用截图，显示一个深色阴影的空白窗口。在底部左右角显示小猫精灵图像。猫的尾巴指向相反方向。

图 7-10 使用精灵表后位置正确的猫

请注意，我们本可以继续使用作为精灵加载的单个图像，这对于我们游戏的性能可能不会有太大影响，但对于更大的游戏，单个精灵表可能具有巨大优势。这种方法也展示了实体组件系统通常可以非常灵活；我们通过选择不同的包来切换玩家的部分视觉组件，但游戏的其他部分保持不变。展望未来，我们可以使用纹理图集结合该图集中的索引来引用精灵。



## 7.7 移动猫咪

现在猫咪被精美地渲染出来了，但它们仍是静止的。我们想通过键盘来控制它们。

第一步是确定每个玩家可用的输入指令。我们希望左侧玩家使用 `A` 和 `D` 键，而右侧玩家使用左箭头和右箭头。我们可以在 `Side` 枚举上实现两个方法（清单 7-6），根据当前侧面返回对应左右移动的按键。Bevy 使用 `KeyCode` 枚举来表示这些按键，我们将指定用于控制的按键。在较大的应用中，我们可能会从配置文件中加载这些按键，以便在游戏中轻松自定义按键绑定，但在这里直接硬编码就足够了。

在向 `Side` 枚举添加方法的同时，我们还将提供一个 `range` 方法。每个猫咪玩家将被限制在自己的半区，就像在真实的排球场上一样。我们将根据玩家所在半区，在此方法中编码其允许的活动范围；在处理玩家时，可以调用 `range` 来确保玩家没有越出它的游戏区域。

```
impl Side {
    // 获取向左移动的按键码
    fn go_left_key(&self) -> KeyCode {
        match self {
            Side::Left => KeyCode::A,
            Side::Right => KeyCode::Left,
        }
    }
    // 获取向右移动的按键码
    fn go_right_key(&self) -> KeyCode {
        match self {
            Side::Left => KeyCode::D,
            Side::Right => KeyCode::Right,
        }
    }
    // 确定猫咪的允许活动范围
    fn range(&self) -> (f32, f32) {
        match self {
            Side::Left => (
                PLAYER_WIDTH / 2.0,
                ARENA_WIDTH / 2.0 - PLAYER_WIDTH / 2.0
            ),
            Side::Right => (
                ARENA_WIDTH / 2.0 + PLAYER_WIDTH / 2.0,
                ARENA_WIDTH - PLAYER_WIDTH / 2.0,
            ),
        }
    }
}
清单 7-6：实现半区相关方法
```

至此，你已经准备好创建第一个非启动系统。可以按照清单 7-7 编写定义玩家系统的 `player` 函数。首先，让我们看看提供给该函数的参数，这些参数将在函数被调用时由 Bevy 框架自动填充：

- `keyboard_input: Res<Input<Keyboard>>`：提供对键盘输入资源的引用。可用于判断当前按下了哪些键。
- `time: Res<Time>`：提供对时间资源的引用。由于我们的 `player` 系统函数在不同步骤之间的调用时间可能不同，我们将使用此资源来确定自上次步骤以来的时间，这有助于确保玩家移动的平滑。
- `mut query: Query<(&mut Player, &mut Transform)>`：一个 `Query`，可以迭代遍历，提供每个同时拥有 `Player` 和 `Transform` 组件的实体，并且对两者都提供可变引用。

这里值得花点时间深入探讨 `Query` 类型的优雅之处。我们想编写一个移动玩家的系统；要移动玩家，我们需要从该玩家获取一些信息（它在哪一侧，因此它可以移动到哪里以及它响应哪些输入），然后修改该玩家的变换。通过将 `Player` 的共享引用和 `Transform` 的可变引用放入查询中，Bevy 将为我们提供一个迭代器，迭代所有同时拥有这两个组件的实体。我们可以忽略玩家实体拥有的所有其他组件，只关注变换。这非常具有组合性和可扩展性；`player` 系统将作用于任何拥有这对组件的实体。

```
const PLAYER_SPEED: f32 = 60.0;

fn player(
    keyboard_input: Res<Input<KeyCode>>,
    time: Res<Time>,
    mut query: Query<(&mut Player, &mut Transform)>,
) {
    for (player, mut transform) in query.iter_mut() {
        let left = if keyboard_input.pressed(
            player.side.go_left_key())
        {
            -1.0f32
        } else {
            0.0
        };
        let right = if keyboard_input.pressed(
            player.side.go_right_key())
        {
            1.0f32
        } else {
            0.0
        };
        let direction = left + right;
        let offset = direction * PLAYER_SPEED
            * time.raw_delta_seconds();
        // 应用移动增量
        transform.translation.x += offset;
        let (left_limit, right_limit) = player.side.range();
        transform.translation.x = transform.translation.x.clamp(
            left_limit, right_limit);
    }
}

// ...
fn main() {
    App::new()
        // ... 其他系统和设置
        .add_system(player)
        .run();
}
清单 7-7：玩家系统
```

在 `player` 函数的实际代码中，第一部分是判断玩家是否有向左或向右移动的请求。你可以查询 `Input` 资源来查看按下的按钮中是否有匹配该玩家向左或向右移动的按钮。我们使用两个变量 `left` 和 `right`，如果相应的按钮被按下，则分别设置为 `-1.0` 和 `1.0`，否则设置为零。这样我们可以通过简单相加来计算总方向，如果两个按钮都未按下或都按下，最终的方向变量则为 `0.0`。

接下来，你需要确定玩家在此时间步内的总移动量。为了让玩家平稳移动，可以在 `PLAYER_SPEED` 中设置一个固定速度。系统两次执行之间的时间差可以从 `time.raw_delta_seconds()` 读取。（`raw` 前缀让我们可以直接以 `f32` 形式获取秒数，而不是作为 Rust `Duration` 类型的中间表示。）最终的移动公式就是移动距离乘以方向（可能为 `0.0`，表示没有移动），得到如下公式：

*偏移量* = *移动方向* × *玩家速度* × *时间增量*

对应下面这行代码：

```
let offset = direction * PLAYER_SPEED * time.raw_delta_seconds();
```

一旦计算出了移动偏移量，我们就可以更新玩家的 *X* 坐标位置：

*x*[*之后*] = *x*[*之前*] + *偏移量*

我们可以使用 `transform.translation.x` 获取当前位置（*x*[*之前*]）。因此，最终位置就是 `transform.translation.x + offset`。

然而，如果我们不限制 `transform.translation.x` 的范围，玩家可能会移出窗口或进入对方的场地。因此，我们必须将 `transform.translation.x` 的值限制在场地的一半范围内。左侧玩家的范围是 `[0, arena_width / 2]`，右侧玩家是 `[arena_width / 2, arena_width]`。我们已经将这些限制编码为 `Side` 枚举返回的方法，其中包括了对每个玩家宽度的调整。实施这一限制的最简单方法是获取限制值，然后将它们传入 `clamp` 函数。该函数接收一个值，如果它超出给定的最小值和最大值，则将其“钳制”为最小值或最大值。这是一种简单的方法来确保每个玩家不能移出其指定区域，并且可以通过尝试移动猫咪来测试（图 7-11）。

![](img/484794_2_En_7_Fig11_HTML.jpg)

**图 7-11**
通过键盘移动猫咪玩家



### 7.8 创建 `Ball`

既然玩家已经准备就绪，那么让我们将球引入游戏（我们不打算添加球网，因为我们还有很多其他代码要写）。添加 `Ball` 组件与添加 `Player` 一样直接。我们只需添加结构体，用 `#[derive(Component)]` 注解它，并在结构体中添加速度（velocity）和半径（radius）字段（稍后我们会用这些来实现球的运动）。清单 7-8 中的其余代码与我们初始化玩家时所做的非常相似。我们创建了一个新的初始化函数，该函数将实体生成为 `Ball` 和 `SpriteSheetBundle` 的元组，使用传入的图集（atlas）和索引来生成精灵，并将球放置在竞技场的中心（`(ARENA_WIDTH / 2.0, ARENA_HEIGHT / 2.0)`）。这个初始化函数在更广泛的 `setup` 函数中被调用，并从我们加载的精灵表中的适当位置选择精灵。运行这段新代码后，我们就能在竞技场中看到球了（图 7-12）。

```rust
const BALL_VELOCITY_X: f32 = 30.0;
const BALL_VELOCITY_Y: f32 = 0.0;
const BALL_RADIUS: f32 = 4.0;

#[derive(Component)]
pub struct Ball {
    pub velocity: Vec2,
    pub radius: f32,
}

/// 在竞技场中间附近初始化一个球。
fn initialize_ball(
    commands: &mut Commands,
    asset_server: &Res<AssetServer>,
    atlas: Handle<TextureAtlas>,
    ball_sprite: usize,
) {
    commands.spawn((
        Ball {
            velocity: Vec2::new(BALL_VELOCITY_X, BALL_VELOCITY_Y),
            radius: BALL_RADIUS,
        },
        SpriteSheetBundle {
            sprite: TextureAtlasSprite::new(ball_sprite),
            texture_atlas: atlas,
            transform: Transform::from_xyz(
                ARENA_WIDTH / 2.0,
                ARENA_HEIGHT / 2.0,
                0.0,
            ),
            ..default()
        },
    ));
}

fn setup(
    // ...
) {
    // ... 设置猫的索引
    let ball_corner = Vec2::new(1.0, 1.0);
    let ball_size = Vec2::new(8.0, 8.0);
    // 创建纹理图集句柄。
    let ball_index =
        sprite_atlas.add_texture(Rect::from_corners(
            ball_corner,
            ball_corner + ball_size
        ));
    // ... 初始化相机 ...
    initialize_ball(
        &mut commands,
        &asset_server,
        texture_atlas_handle.clone(),
        ball_index,
    );
    // ... 初始化玩家 ...
}
```

*清单 7-8：创建球组件并初始化它*

![](img/484794_2_En_7_Fig12_HTML.jpg)  
*标题为“Cat Volleyball”的应用程序截图。猫咪精灵图像代表左、右玩家，分别位于屏幕的左右两侧角落，球显示在中间。*

*图 7-12：球已添加到竞技场*

### 7.9 无法抵抗重力

请注意，在上一节中，我们让球根据 `(BALL_VELOCITY_X, BALL_VELOCITY_Y)` 以初始速度向右移动。我们现在需要实现一个新系统来移动球。如果我们直接复制玩家移动的代码，球只会一直向右漂移，直到移出屏幕。相反，我们需要模拟重力，让球向下缓慢加速，同时保持其向右的速度。清单 7-9 中的代码实现了 `move_ball` 系统，正是完成了这个功能。

```rust
pub const GRAVITY_ACCELERATION: f32 = -40.0;

fn move_ball(
    time: Res<Time>,
    mut query: Query<(&mut Ball, &mut Transform)>
) {
    for (mut ball, mut transform) in query.iter_mut() {
        // 应用移动增量
        transform.translation.x += ball.velocity.x
            * time.raw_delta_seconds();
        transform.translation.y += (ball.velocity.y
            + time.raw_delta_seconds()
            * GRAVITY_ACCELERATION / 2.0)
            * time.raw_delta_seconds();
        ball.velocity.y += time.raw_delta_seconds()
            * GRAVITY_ACCELERATION;
    }
}

// ...
fn main() {
    App::new()
        // ...
        .add_system(move_ball)
        // ...
}
```

*清单 7-9：球运动系统*

该系统接收资源 `Res<Time>` 以及一个查询，该查询返回带有 `Ball` 和 `Transform` 组件的实体。由于在 *x* 方向上没有加速度，我们可以直接写出新的 *x* 位置为旧位置加上速度乘以时间（增量）：

```
x = x + 速度 * 时间差
```

对于 *y* 方向，基于加速度的定义：

![$$ {\displaystyle \begin{array}{l}x(t)=\frac{\mathrm{d}}{\mathrm{d}x}v(t)\\ {}v(t)=\frac{\mathrm{d}}{\mathrm{d}x}y(t)\end{array}} $$](img/484794_2_En_7_Chapter_TeX_Equa.png)

可能会有人倾向于写出以下代码：

```
速度 = 速度 + 加速度 * 时间差
y = y + 速度 * 时间差
```

然而，这种方法（称为**欧拉积分**）会引入一些依赖于时间差的误差，当时间差不稳定时，这种误差是明显的。如果帧率不同，球的轨迹也会略有不同。为了解决这个问题，我们使用一种不同的算法，称为**速度韦尔莱积分**：

```
y = y + (速度 + 时间差 * 加速度 / 2) * 时间差
速度 = 速度 + 加速度 * 时间差
```

将其转换为清单 7-9 中的代码后，我们得到了一个更精确的球下落模拟。我们只需将新的 `move_ball` 系统添加到我们的 Bevy 应用程序中，速度和位置就会在每一帧被更新。

![](img/484794_2_En_7_Fig13_HTML.jpg)  
*标题为“Cat Volleyball”的应用程序截图。猫咪精灵图像代表左、右玩家，分别位于屏幕的左右两侧角落，球正在向右移动。*

*图 7-13：球因重力而运动*

现在，如果我们运行 `cargo run`，球会向右射出，并沿一条美丽的曲线下落（图 7-13）。



### 让球弹跳起来

现在球可以自然下落了，但它会穿过地板和猫玩家。为了使游戏可玩，我们需要实现一个弹跳系统，让球在碰到窗口边界或玩家时会弹起。实现方法很简单，只需为游戏添加另一个系统（代码清单 7-10），不过这将是目前实现过的最复杂的系统。请注意，`bounce`函数的参数中包含一对查询——一个用于球体，一个用于玩家。这样我们可以同时查询两个组件，因为确定它们是否发生碰撞需要同时获取球体和玩家。

在开始本节之前，需要先添加`rand`依赖包（我们将用它为弹跳增加随机性）：

```bash
$ cargo add rand
```

然后，可以添加弹跳系统的骨架代码。

```rust
use rand::Rng;
// ... 导入和其他系统
fn bounce(
    mut ball_query: Query,
    player_query: Query,
) {
    for (mut ball, ball_transform) in ball_query.iter_mut() {
        let ball_x = ball_transform.translation.x;
        let ball_y = ball_transform.translation.y;
        if ball_y = (ARENA_HEIGHT - ball.radius) && ball.velocity.y > 0.0
        {
            ball.velocity.y = -ball.velocity.y;
        } else if ball_x = (ARENA_WIDTH - ball.radius) && ball.velocity.x > 0.0
        {
            ball.velocity.x = -ball.velocity.x;
        }
        // ... 额外碰撞检测
    }
}
// ... 其他系统和设置
fn main() {
    App::new()
    // ...
    .add_system(bounce)
    // ...
}
```

**代码清单 7-10** - 弹跳系统骨架

![图 7-14](img/484794_2_En_7_Fig14_HTML.jpg)

四幅线图展示了一个方形游戏区域，其中用相对于 x 轴和 y 轴的位置标记了球的半径。上方一行，球从底部移动到顶部。下方一行，球沿中心从左向右移动。

**图 7-14** - 边缘弹跳效果。程序启动时你应该看到球向右下方下落（在书本中展示运动物体相当困难）

首先，我们来处理窗口边缘的弹跳。在每一帧中，我们追踪球的位置；如果球超出了任意边缘，并且其速度会让球继续向外移动，那么我们就反转该轴向上的速度。例如，如果球超出右边缘，且其*x*方向速度为+10 像素/秒（即向右移动），则将 x 方向速度翻转为-10 像素/秒（即向左移动）。将这个思路推广到四个边缘，就得到了代码清单 7-11。代码清单 7-10 中的四种情况在图 7-14 中进行了说明。

```rust
use rand::Rng;
// ...
fn point_in_rect(
    x: f32, // 球的 x 和 y 位置
    y: f32,
    left: f32, // 玩家方框的边界
    bottom: f32,
    right: f32,
    top: f32,
) -> bool {
    x >= left && x = bottom && y ,
    player_query: Query,
) {
    for (mut ball, ball_transform) in ball_query.iter_mut() {
        // ... 之前的边缘碰撞代码 ...
        for (player, player_trans) in player_query.iter() {
            let player_x = player_trans.translation.x;
            let player_y = player_trans.translation.y;
            if point_in_rect(
                ball_x,
                ball_y,
                player_x - PLAYER_WIDTH / 2.0 - ball.radius,
                player_y - PLAYER_HEIGHT / 2.0 - ball.radius,
                player_x + PLAYER_WIDTH / 2.0 + ball.radius,
                player_y + PLAYER_HEIGHT / 2.0 + ball.radius,
            ) {
                if ball.velocity.y  {
                    ball.velocity.x = ball.velocity.x.abs()
                    * rng.gen_range(0.6..1.4)
                }
                Side::Right => {
                    ball.velocity.x = -ball.velocity.x.abs()
                    * rng.gen_range(0.6..1.4)
                }
            }
        }
    }
}
}
// ...
```

**代码清单 7-11** - 边缘弹跳处理

我们还需要让球在碰到玩家时弹起。否则，球会像穿过空气一样穿过玩家。我们不需要定义玩家的轮廓并做真实的物理碰撞模拟。可以将玩家想象成一个矩形框，如果球的位置落在这个框内，就认为球与玩家发生了碰撞（图 7-15）。我们可以将这个碰撞逻辑封装到一个辅助函数中，以简化主要碰撞代码（代码清单 7-11）。

当球发生碰撞时，我们不按照物理规律计算弹回方向。而是反转*y*轴速度，让下落的球改为向上弹起。对于*x*轴，我们强制球飞向对手方向。因此对于左侧玩家，球被击中后将向右飞，反之亦然。实现方法是先取当前速度的绝对值，再赋予正确的符号。为了让游戏更有可玩性，我们使用`rand`依赖包在碰撞时随机加快或减慢球在*x*轴上的速度，使球的轨迹难以预测。通过采用这些规则，我们在保持计算简单的同时保持了游戏趣味性。

![图 7-15](img/484794_2_En_7_Fig15_HTML.jpg)

示意图展示了玩家右上边缘与球在方形游戏区域内的碰撞。

**图 7-15** - 玩家与球的碰撞检测


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 7.11 计分

游戏现在完全可以玩了，但我们还得用纸和笔来记分。为了让游戏替我们追踪分数，正如你所猜想的，我们只需再启动一个系统。

我们的算法应该如下所示：

1.  如果球碰到了底部边界（即，球的中心距离地面小于一个半径），就算进球。
2.  我们检查球的 *x* 坐标，看它在场地的左侧还是右侧。如果在右侧，则左侧玩家得分，反之亦然（球落在右侧意味着右侧玩家未能将球回击，因此左侧玩家得分）。
3.  将球重新定位到场地的中心。将球的 *y* 轴速度重置为零。反转球的 *x* 轴速度，使球朝得分者的方向射去；这是为了模拟发球权的转换。

这段代码可以像清单 7-12 那样轻松实现。

```
// ... 导入和系统 ...
fn scoring(
mut query: Query,
) {
for (mut ball, mut transform) in query.iter_mut() {
let ball_x = transform.translation.x;
let ball_y = transform.translation.y;
if ball_y < ball.radius {
// 触地
if ball_x <= ARENA_WIDTH / 2.0 {
println!("右侧玩家得分");
// 改变方向
ball.velocity.x = ball.velocity.x.abs();
} else {
println!("左侧玩家得分");
// 改变方向
ball.velocity.x = -ball.velocity.x.abs();
}
// 将球重置到中间
transform.translation.x = ARENA_WIDTH / 2.0;
transform.translation.y = ARENA_HEIGHT / 2.0;
ball.velocity.y = 0.0; // 重置为自由落体
}
}
}
// ... 设置 ...
fn main() {
App::new()
// ...
.add_system(scoring)
// ...
.run();
}
清单 7-12
计分系统算法
```

在清单 7-12 中，我们只打印了谁得分，但我们不能指望玩家去查看游戏的日志文件。所以，我们将使用文本资源直接在屏幕上显示分数。

首先，我们需要创建一个资源数据结构来保存分数，如下所示：

```
#[derive(Resource)]
struct Score {
left: usize,
right: usize,
}
```

然后，在 `scoring` 函数中，我们可以将数据存储在 `Score` 结构体中，而不是打印到日志中（清单 7-13）。注意，我们在函数的参数中添加了 `ResMut<Score>`，这将使我们可以获得对 Bevy 引擎自动创建的单个 `Score` 资源的可变引用。每次他们得分时，我们将分数加一，并将数字限制在 999，这样文本就不会溢出屏幕。

```
fn scoring(
mut query: Query,
mut score: ResMut,
) {
for (mut ball, mut transform) in query.iter_mut() {
let ball_x = transform.translation.x;
let ball_y = transform.translation.y;
if ball_y < ball.radius {
// 触地
if ball_x <= ARENA_WIDTH / 2.0 {
score.right += 1;
// 改变方向
ball.velocity.x = ball.velocity.x.abs();
} else {
score.left += 1;
// 改变方向
ball.velocity.x = -ball.velocity.x.abs();
}
// 将球重置到中间
transform.translation.x = ARENA_WIDTH / 2.0;
transform.translation.y = ARENA_HEIGHT / 2.0;
ball.velocity.y = 0.0; // 重置为自由落体
}
}
}
清单 7-13
在 ScoreBoard 中保存分数
```

现在我们已经准备好了分数，可以用两个 `ScoreBoard` 实体在屏幕上显示它。我们首先创建一个带有 `Side` 字段的 `ScoreBoard` 组件结构体，以区分两个玩家。然后，我们添加一个 `initialize_scoreboard()` 函数，如清单 7-14 所示，类似于我们初始化球和球员的方式。初始化函数创建一个实体，该实体包含一个 `Scoreboard` 组件以及 `TextBundle` 中的一组组件。我们可以通过设置文本样式来设置字体大小、颜色和字体本身，我们通过将字体文件 `fonts/square.ttf` 加载到资源服务器中来做到这一点。^(¹⁵⁸) 我们允许初始化函数提供水平位置，但将所有记分牌的垂直位置固定在同一高度。请注意，对于文本元素，其位置是以像素为单位从屏幕左上角像素给出的；这些像素并不对应我们为球和球员建立的坐标系。创建了初始化函数后，我们可以调用它两次，为每个玩家的分数创建一个独立的记分牌。

```
// ... 其他常量 ...
pub const SCORE_FONT_SIZE: f32 = 20.0;
#[derive(Component)]
struct ScoreBoard {
side: Side
}
fn initialize_scoreboard(
commands: &mut Commands,
asset_server: &Res,
side: Side,
x: f32,
) {
commands.spawn((
ScoreBoard { side },
TextBundle::from_sections([
TextSection::from_style(TextStyle {
font_size: SCORE_FONT_SIZE,
color: Color::WHITE,
font: asset_server.load("fonts/square.ttf"),
})])
.with_style(Style {
position_type: PositionType::Absolute,
position: UiRect {
top: Val::Px(25.0),
left: Val::Px(x),
..default()
},
..default()
})
.with_text_alignment(match side {
Side::Left => TextAlignment::Left,
Side::Right => TextAlignment::Right,
}),
));
}
// ... 其他系统 ...
fn setup(
mut commands: Commands,
asset_server: Res,
mut texture_atlases: ResMut>,
) {
// ...
initialize_scoreboard(
&mut commands,
&asset_server,
Side::Left, ARENA_WIDTH / 2.0 - 25.0
);
initialize_scoreboard(
&mut commands,
&asset_server,
Side::Right,
ARENA_WIDTH / 2.0 + 25.0
);
}
fn main() {
App::new()
// ...
.insert_resource(Score { left: 0, right: 0 })
// ...
.run();
}
清单 7-14
初始化 UiText 实体
```

现在你已经初始化了你的记分板，但还需要处理更新记分板和计算分数。这涉及到创建一个新的系统函数 `score_display`，它将根据每个玩家的当前分数更新记分板（清单 7-15）。

我们首先通过传入一个查询来获取所有带有 `Transform` 的球体，以及对 `Score` 资源的引用来实现 `scoring` 系统函数。如果球碰到地面（相当于球的 *y* 位置小于球的半径），我们判断球在球场的哪一半，并给另一侧的玩家加一分。然后我们将球的 *x* 速度设置为指向刚赢得该分的球员，这表示另一名球员获得了发球权。接着，球被重置到场地中心，并将速度设为零。

我们添加第二个系统 `score_display`，用当前分数更新记分板。它的工作方式是查询所有同时带有 `Text` 和 `ScoreBoard` 组件的实体，然后根据记分板的 `Side` 字段取出正确的分数来更新文本。

当这一切完成后，并将这两个新系统添加并运行，记分板将如图 7-16 所示。

![](img/484794_2_En_7_Fig16_HTML.jpg)

一张标题为“猫咪排球”的应用程序截图。小猫咪精灵图代表了左侧和右侧的玩家，分别在屏幕的左上角和右上角标出，球正朝左侧玩家移动。顶部显示的分数分别为 5 和 4。

图 7-16

显示分数。注意分数值可能不会居中，特别是如果你的应用程序出现在比游戏区域更大的窗口中时

```
// ...
fn scoring(
mut query: Query,
mut score: ResMut,
) {
for (mut ball, mut transform) in query.iter_mut() {
let ball_x = transform.translation.x;
let ball_y = transform.translation.y;
if ball_y ,
mut query: Query
) {
for (mut text, scoreboard) in query.iter_mut() {
text.sections[0].value = match scoreboard.side {
Side::Left => score.left.to_string(),
Side::Right => score.right.to_string(),
};
}
}
// ...
fn main() {
App::new()
// ...
.add_system(scoring)
.add_system(score_display)
.run();
}
清单 7-15
在 WinnerSystem 中更新 UI 上的分数
```



### 7.12 让音乐响起来

现在我们已经有了一个完整的游戏，但如果没有音效和背景音乐，总感觉还差些什么。为了能在游戏中播放音乐，我们首先需要添加一个音频资源，并更新代码中的几个地方，以便加载我们想要的音频片段（列表 7-16）。`Bevy` 中的音频系统非常简单，但它能完成我们基础游戏所需的一切功能。

```rust
#[derive(Component)]
pub struct Ball {
    pub velocity: Vec2,
    pub radius: f32,
    pub bounce: Handle<AudioSource>, // 弹跳音频源
    pub score: Handle<AudioSource>,  // 得分音频源
}
// ...
fn initialize_ball(
    // ...
) {
    let bounce_audio = asset_server.load("audio/bounce.ogg");
    let score_audio = asset_server.load("audio/score.ogg");
    commands.spawn((
        Ball {
            velocity: Vec2::new(BALL_VELOCITY_X, BALL_VELOCITY_Y),
            radius: BALL_RADIUS,
            bounce: bounce_audio,
            score: score_audio,
        },
        // ...
    ));
}
// ...
fn setup(
    mut commands: Commands,
    asset_server: Res<AssetServer>,
    mut texture_atlases: ResMut<Assets<TextureAtlas>>,
    audio: Res<Audio>, // 添加的音频子系统
) {
    audio.play_with_settings(
        asset_server.load(
            "audio/Computer_Music_All-Stars_-_Albatross_v2.ogg"
        ),
        PlaybackSettings::LOOP.with_volume(0.25),
    );
    // ...
}
```

**列表 7-16** 加载 AudioBundle

你将为 `Ball` 添加两个新字段：`bounce` 和 `score`，它们都是指向 `AudioSource` 的句柄。这些字段通过将声音文件加载到资源服务器中，然后传递句柄来进行初始化，并用于球的音效。我们还可以在主设置函数中加载背景音乐文件，然后循环播放，为游戏营造一些整体氛围。

```rust
fn bounce(
    mut ball_query: Query<(&mut Ball, &mut Transform)>,
    player_query: Query<(&Player, &Transform)>,
    audio: Res<Audio>, // 添加的音频资源
) {
    for (mut ball, ball_trans) in ball_query.iter_mut() {
        let ball_x = ball_trans.translation.x;
        let ball_y = ball_trans.translation.y;
        if ball_y >= (ARENA_HEIGHT - ball.radius)
            && ball.velocity.y > 0.0
        {
            audio.play(ball.bounce.clone()); // 添加弹跳音效
            ball.velocity.y = -ball.velocity.y;
        } else if ball_x <= (ARENA_WIDTH - ball.radius)
            && ball.velocity.x > 0.0
        {
            audio.play(ball.bounce.clone()); // 添加弹跳音效
            ball.velocity.x = -ball.velocity.x;
        }
        for (player, player_trans) in player_query.iter() {
            let player_x = player_trans.translation.x;
            let player_y = player_trans.translation.y;
            if point_in_rect(
                // ...
            ) {
                if ball.velocity.y < 0.0 {
                    audio.play(ball.bounce.clone()); // 添加弹跳音效
                    // ... 玩家碰撞的剩余代码 ...
                }
            }
        }
    }
}
// ...
fn scoring(
    mut query: Query<(&mut Ball, &mut Transform)>,
    mut score: ResMut<Score>,
    audio: Res<Audio>, // 添加的音频资源
) {
    for (mut ball, mut transform) in query.iter_mut() {
        let ball_x = transform.translation.x;
        let ball_y = transform.translation.y;
        if ball_y < ball.radius {
            audio.play(ball.score.clone()); // 播放得分音效
            // ... 触地判定的剩余代码 ...
        }
    }
}
```

**列表 7-17** 用于加载背景音乐的音频模块

最后一步是更新我们的弹跳和得分代码，使其实际播放我们为球加载的音效（列表 7-17）。我们需要同时更新 `bounce` 和 `scoring` 系统。在这两个系统中，我们都添加一个新的 `Res<Audio>` 参数来获取音频资源的引用。对于 `bounce`，我们需要在球击中竞技场两侧和顶部（但不包括底部，因为那将由 `scoring` 处理）时播放球的弹跳音效。与此同时，我们还应该移除使球在地板上弹跳的代码，以避免弹跳系统和得分系统之间可能发生的数据竞争。我们还添加了一个球击中玩家时的弹跳音效。最后，在 `scoring` 函数中，每当玩家得分（相当于球触底）时，你也需要添加 `audio.play`。

至此，我们终于有了一个能正常运行的游戏！我们学习了如何使用精灵表在屏幕上渲染玩家和球。然后我们添加了键盘控制，让我们可以操控玩家。我们添加了几个系统来处理诸如重力和弹跳之类的简单物理逻辑。我们使用 `Score` 资源来计分，并通过一些 `Scoreboards` 来显示分数。最后，我们为游戏添加了背景音乐和音效，使其更加生动有趣。

### 7.13 其他选择

就功能完备的游戏引擎而言，`Bevy` 已成为明确的领导者，但 Rust 游戏开发领域还有许多其他选择。存在其他游戏引擎，例如 `Piston` 和 `ggez`。但是，`Piston` 目前的开发活跃度不如 `Bevy`，而 `ggez` 则采取了不同的路径，只专注于 2D 游戏。与 Unity 和 Unreal Engine 等商业引擎相比，这些游戏引擎仍然相对年轻，并且还有许多其他曾经相对流行但后来兴衰交替的 Rust 游戏引擎（例如 `Amethyst`，其开发者已转向开发 `Bevy`）。这些框架也还远不如 `SDL2` 和 `OpenGL` 等常用图形库成熟。

如果你想使用一个更成熟的引擎，你可以选择使用现有库的 Rust 绑定。正如 Rust 游戏“A Snake’s Tale”的作者 Michael Fairley 在他的博客文章^((159))中所演示的那样，你可以使用 Rust 绑定到 `SDL2` 和 `OpenGL` 等库来构建游戏。Unity 和 Godot 引擎都有非常好的 Rust 绑定可用（特别是 `Godot-Rust`）。你还可以选择用于数学计算、图像和字体渲染的 crate，并将它们与这些引擎封装器结合起来制作游戏。你需要更多经验才能将这些整合在一起，但如果你是一位经验丰富的游戏开发者，熟悉其他语言（例如 C/C++）中的这些库，这可能是快速上手的一种简单方法。

**注意**

你会发现 Rust 社区喜欢使用“Are we X yet”系列的网站来追踪某个领域的进展。这源于 Mozilla 社区的传统，许多 Rustacean 也参与其中。每当有一个重大项目或某个需要追踪进度的特定目标时，就会有人建立一个“Are we X yet”网站来追踪它。你可以在 `https://wiki.mozilla.org/Areweyet` 找到所有“are we yet”网站的列表。

Rust 的游戏生态系统仍处于早期阶段，但显示出巨大的潜力。与 Rust 的许多其他领域一样，有一个“Are we game yet”页面来追踪游戏开发生态系统的进展：`http://arewegameyet.com/`。在这个网站上，你会发现许多有用的 crate，它们可以帮助满足你的游戏开发需求。你还会找到一份使用 Rust 构建的游戏列表。如果你不确定选择哪个游戏引擎，那么看看现有的游戏并弄清楚它们使用了哪些库，可能是个好主意。

### 7.14 总结

在本章中，你使用 Rust 和 `Bevy` 构建了一个简单的游戏。你学习了实体组件系统以及这种架构在游戏开发中的用法。你通过设置屏幕、摄像头和角色创建了一个简单的游戏。你添加了物理和碰撞处理逻辑，使角色和球能够移动。然后你扩展了游戏，增加了音乐和计分功能。在下一章中，你将离开虚拟世界，开发一些与物理设备交互的代码。

**脚注**  
1  
2  
3  
4  
5  
6  
7  
8



