## 表 7-3. (*续*)

```void imageChosen( File f ) {
  函数头 for imageChosen

  if( f.exists() ) {
    检查 f 是否有效

    original = loadImage(
      使用绝对路径加载图像；此图像不在
      f.getAbsolutePath() );
      数据子文件夹中

    imgw = original.width;
      准备计算以缩小图像；设置
        imgw

    imgh = original.height;
      设置 imgh

    aspect = imgw/imgh;
      计算宽高比

    imgh = min(imgh,400);
      按需调整大小

    imgw = imgh * aspect;
      如果 imgh 未改变，则 imgw 不变

    background(200);
      清除窗口

    image(original, 10,10,imgw,imgh);
      显示图像

    okay = true;
      设置布尔值
  }
  关闭 if f exists
}
关闭 imageChosen

void mouseClicked() {
  函数头 for mouseClicked

  for (int i=0;i<3;i++) {
    遍历所有按钮

    if (fontButtons[i].
      鼠标是否悬停在此按钮上？
      isOver(mouseX,mouseY)) {
        chosenFont = fontButtons[i].ft;
          设置 chosenFont

        textFont(chosenFont);
          设置当前字体

        textAlign(LEFT);
          设置对齐方式

        break;
          离开 for 循环
    }
    关闭 if isOver
  }
  关闭 for 循环
  loop();
    恢复循环
}
关闭 mouseClicked
```

(*续*)

# 第 7 章 使用文件制作节日贺卡