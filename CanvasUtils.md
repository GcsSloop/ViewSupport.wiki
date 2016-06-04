这是一个Canvas辅助工具，封装一些Canvas中没有但很常用的方法。

目前来时，只有一个功能，根据两个点(Point)来绘制线段，它的方法如下:

``` java
public void drawLine(Point p1, Point p2, Canvas canvas, Paint paint)

public void drawLine(PointF p1, PointF p2, Canvas canvas, Paint paint)
```

使用之前需要传递进一个 Canvas 以获取到该工具， 使用方式大致如下:

``` java
    CanvasUtils canvasUtils = new CanvasUtils(canvas);

    Point p1 = new Point(100,100);
    Point p2 = new Point(500,500);

    canvasUtils.drawLine(p1, p2, canvas, mDeafultPaint);
```

![](http://ww2.sinaimg.cn/large/005Xtdi2jw1f4i5nqyjkwj30dw0nhgm9.jpg)

<br/>
<br/>
<br/>


