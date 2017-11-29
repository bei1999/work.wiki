## 前言
前面用canvas 简单实现了一个数字表，接下来丰富下这个表！

## 目标
练习使用canvas 的其他方法，添加指针和表盘刻度

## 过程
指针 没有美工！暂时圆点代替吧。drawCircle
表盘刻度 360 先均分吧 drawLine
指针要旋转 canvas rotate（）

```java
 for (int i = 0; i < DEFAULT_TOTAL_CLOCK_SCALE_LINE_NUM; i++) {
            canvas.drawLine(mClockViewCenterX, clockScaleLineStartY,
                    mClockViewCenterX, clockScaleLineEndY, mPaint);
            canvas.rotate(ANGLE_PER_SCALE, mClockViewCenterX, mClockViewCenterY);
        }
```

红点
```java
mPaint.setColor(mClockPointColor);
        canvas.drawCircle(mClockPointCenterX, mClockPointCenterY, mClockPointRadius, mPaint);
```

测量部分
```java
        int len = w > h ? h : w;
        mClockViewRectF.set(0, 0, len, len);
        mClockViewRectF.offset((w - len) / 2, (h - len) / 2);
        mClockViewCenterX = (int) mClockViewRectF.centerX();
        mClockViewCenterY = (int) mClockViewRectF.centerY();
        mDigitalTimeTextStartX
```
接下来还需找ui完善下表头等

