## 前言
有段时间没有练习自定义view ondraw（）手绘图形相关，今天有人提问饼状图怎么画，我就试着画一个玩玩！

## 分析
饼状图其实是多个不同的扇形图形组成，每个图形根据百分百换算成度数，定义一个bean传入一组数据，然后刷新ondraw(),上面可以显示写文字，颜色随便吧。

## 实现
定义个module
```java
package com.bei.test.bean;

import android.support.annotation.NonNull;

/**
 * author : lzb
 * e-mail : lizhanbei@cgtn.com
 * time   : 2017/11/24
 * desc   :
 * version: 1.0
 */
public class PieChartBean {

    private String name;        // 名字
    private float value;        // 数值
    private float percentage;   // 百分比
    private int color = 0;      // 颜色
    private float angle = 0;    // 角度

    public PieChartBean(@NonNull String name, @NonNull float value) {
        this.name = name;
        this.value = value;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public float getValue() {
        return value;
    }

    public void setValue(float value) {
        this.value = value;
    }

    public float getPercentage() {
        return percentage;
    }

    public void setPercentage(float percentage) {
        this.percentage = percentage;
    }

    public int getColor() {
        return color;
    }

    public void setColor(int color) {
        this.color = color;
    }

    public float getAngle() {
        return angle;
    }

    public void setAngle(float angle) {
        this.angle = angle;
    }
}
```
自定义个view，这里是单层结构，直接继承view，onSizeChanged()测量下位置，onLayout()不用关系
```java

package com.bei.test.widget;

import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.RectF;
import android.support.annotation.Nullable;
import android.util.AttributeSet;
import android.util.Log;
import android.view.View;

import com.bei.test.bean.PieChartBean;

import java.util.List;

/**
 * author : lzb
 * e-mail : lizhanbei@cgtn.com
 * time   : 2017/11/24
 * desc   : 统计饼状图
 * version: 1.0
 */
public class PieChartView extends View {
    private Paint mPaint;
    private List<PieChartBean> mPieChartBeans;
    private int[] mColors = {0xFFCCFF00, 0xFF6495ED, 0xFFE32636, 0xFF800000, 0xFF808000, 0xFFFF8C69, 0xFF808080,
            0xFFE6B800, 0xFF7CFC00};
    // 饼状图初始绘制角度
    private float mStartAngle = 0;
    // 宽高
    private int mWidth, mHeight;


    public PieChartView(Context context) {
        this(context, null);
    }

    public PieChartView(Context context, @Nullable AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public PieChartView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init();
    }

    private void init() {
        mPaint = new Paint();
        mPaint.setStyle(Paint.Style.FILL);
        mPaint.setAntiAlias(true);

    }

    // 设置起始角度
    public void setStartAngle(int mStartAngle) {
        this.mStartAngle = mStartAngle;
        invalidate();
    }

    // 设置数据
    public void setData(List<PieChartBean> pieChartBeans) {
        this.mPieChartBeans = pieChartBeans;
        initData(pieChartBeans);
        invalidate();
    }

    private void initData(List<PieChartBean> pieChartBeans) {
        if (null == pieChartBeans || pieChartBeans.size() == 0)   // 数据有问题 直接返回
            return;

        float sumValue = 0;
        for (int i = 0; i < pieChartBeans.size(); i++) {
            PieChartBean pie = pieChartBeans.get(i);

            sumValue += pie.getValue();       //计算数值和

            int j = i % mColors.length;       //设置颜色
            pie.setColor(mColors[j]);
        }

        float sumAngle = 0;
        for (int i = 0; i < pieChartBeans.size(); i++) {
            PieChartBean pie = pieChartBeans.get(i);

            float percentage = pie.getValue() / sumValue;   // 百分比
            float angle = percentage * 360;                 // 对应的角度

            pie.setPercentage(percentage);                  // 记录百分比
            pie.setAngle(angle);                            // 记录角度大小
            sumAngle += angle;

            Log.i("angle", "" + pie.getAngle());
        }
    }


    @Override
    protected void onSizeChanged(int w, int h, int oldw, int oldh) {
        super.onSizeChanged(w, h, oldw, oldh);
        mWidth = w;
        mHeight = h;
        Log.d("bei","w"+mWidth+"h:"+mHeight);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);

        if (null == mPieChartBeans)
            return;
        float currentStartAngle = mStartAngle;                    // 当前起始角度
        canvas.translate(mWidth / 2, mHeight / 2);                // 将画布坐标原点移动到中心位置
        float r = (float) (Math.min(mWidth, mHeight) / 2 * 0.8);  // 饼状图半径
        RectF rect = new RectF(-r, -r, r, r);                     // 饼状图绘制区域

        for (int i = 0; i < mPieChartBeans.size(); i++) {
            PieChartBean pie = mPieChartBeans.get(i);
            mPaint.setColor(pie.getColor());
            canvas.drawArc(rect, currentStartAngle, pie.getAngle(), true, mPaint);
            currentStartAngle += pie.getAngle();
        }

    }
}
```
运行截屏

<img src="http://o8ra1yomr.bkt.clouddn.com/piechart.png" width="400"/>


