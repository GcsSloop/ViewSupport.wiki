# CanvasAidUtils


Canvas Aid util， you can use it draw a coordinate system to help you check the view position， like this: 

``` java
        canvas.translate(mViewWidth/2,mViewHeight/2);  

        CanvasAidUtils.drawCoordinateSystem(canvas);  // <- this
```


But, Android has a lot of different screen sizes of device, the default style maybe not suitable for your device。

you can use method `setStyle` to change them:
 




