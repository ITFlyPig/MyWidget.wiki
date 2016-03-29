//解决android中Imageview显示过长的图失败的问题（长/宽）达到一定比例后失败，每个手机的比例不一样

```Java
package com.taoshijie.bizcommon.view;

/**
 * Created by wangyuelin on 16/3/24.
 */

import android.content.Context;
import android.graphics.Bitmap;
import android.graphics.BitmapRegionDecoder;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.Rect;
import android.os.Handler;
import android.text.TextUtils;
import android.util.AttributeSet;
import android.view.View;
import android.widget.ImageView;

import com.astonmartin.debug.TDebug;
import com.astonmartin.image.ImageRequestUtils;
import com.astonmartin.utils.Utils;
import com.squareup.picasso.Picasso;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.InputStream;
import java.lang.ref.WeakReference;

public class LargeImgView extends ImageView {

     BitmapRegionDecoder mDecoder;
     final Rect mRect = new Rect();
    Bitmap[] bs;
    int sw, sh;
     Paint mPaint = new Paint(Paint.FILTER_BITMAP_FLAG);
     float scale; //绘制的时候缩放比例
     int bitmapW, bitmapH;
     int viewShouldHeight;//view应该的高度
    Handler handler;

    Context cxt;
    int screenW;
    int totalPic;//切割bitmap的总数量
     boolean mIsAttachedToWindow;
    String url;
    boolean added;//标识是否添加了图片

    public LargeImgView(Context context) {
        this(context, null);
    }

    public LargeImgView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public LargeImgView(Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
        init(context);

    }

    private void init(Context context) {
        cxt = context;
        screenW = getScreenWidth();
        sw = screenW;
        sh = getScreenHeight(); // 每一个切割的bitmap的高度
        handler = new MyHandler(this);
    }

    public void setLargeBitmap(final Bitmap bm) {
        TDebug.d("wyl", "setLargeBitmap");
        added = true;
        //进行一些后面要用到的初始化操作
        bitmapH = bm.getHeight();
        bitmapW = bm.getWidth();
//        scale = getScreenWidth() / (float)bitmapW; //默认的暂时值，因为后面会更具具体的测量值在重新计算
//        viewShouldHeight = (int) (scale *  bitmapH);
        new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    int w = bm.getWidth();
                    int h = bm.getHeight();
                    //计算出图片应该切割成的份数
                    int c = h / sh;
                    int count = h % sh == 0 ? c : c + 1;
                    totalPic = count;
                    InputStream is = getInputStreamFromBitmap(bm);
                    if (is == null) {
                        return;
                    }
                    mDecoder = BitmapRegionDecoder.newInstance(is, true);
                    bs = new Bitmap[count];
                    for (int i = 0; i < count; i++) {
                        mRect.set(0, sh * i, w, (i + 1) * sh);
                        bs[i] = mDecoder.decodeRegion(mRect, null);
                    }
                    if (bm != null) bm.recycle();
                    TDebug.d("wyl", "切割图片的数量：" + count + " bitmapH:" + bitmapH + " bitmapW" + bitmapW);
                    handler.sendEmptyMessage(0);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);

        TDebug.d("wyl", "scale :" + scale + "  控件的宽度：" + getWidth() + "  bitmap的宽度：" + bitmapW + "  计算得view的高度：" + viewShouldHeight);
        try {
            int top = 0;
            for (int i = 0; bs != null && i < bs.length; i++) {
                canvas.save();
                if (scale != 0) {  //绘制的时候进行一定比例的缩放，让绘制的bitmap能填充View
                    canvas.scale(scale, scale);
                }
                if (bs[i] == null) {
                    return;
                }
                canvas.drawBitmap(bs[i], 0, top, mPaint);
                canvas.restore();
                top += bs[i].getHeight();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }


    private static class MyHandler extends Handler {
        WeakReference<View> wk;
        public MyHandler(View view){
            wk = new WeakReference<View>(view);
        }
        @Override
        public void handleMessage(android.os.Message msg) {
            TDebug.d("wyl", " handleMessage");
            wk.get().requestLayout();
        }
    }

    /*
    * 从bitmap获得流
    * */
    private InputStream getInputStreamFromBitmap(Bitmap bitmap) {
        if (bitmap == null) {
            return null;
        }
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        bitmap.compress(Bitmap.CompressFormat.JPEG, 100, baos);
        InputStream is = new ByteArrayInputStream(baos.toByteArray());
        return is;
    }

    public int getScreenWidth() {
        return getContext().getResources().getDisplayMetrics().widthPixels;
    }

    public int getScreenHeight() {
        return getContext().getResources().getDisplayMetrics().heightPixels;
    }


    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        //重新计算为合适的值
        int width = measureWidth(widthMeasureSpec);
        if(bitmapW > 0){
            scale = width / (float)bitmapW;
        }
        int height = measureHeight(heightMeasureSpec);
        setMeasuredDimension(width ,height);
        TDebug.d("wyl", "计算宽高：宽：" + width + " height:" + height );

    }

    /*
    * 测量宽度
    * */
    private int measureWidth(int measureSpec){
        int result = 0;
        int specMode = MeasureSpec.getMode(measureSpec);
        int specSize = MeasureSpec.getSize(measureSpec);
        if(specMode == MeasureSpec.EXACTLY){
            result = specSize;
        }else if(specMode == MeasureSpec.AT_MOST){
            //bitmap的宽度
            if(bitmapW == 0){
                result = Utils.getScreenWith(getContext());
            }else{
                result = bitmapW;
            }

        }
        return result;
    }

    /*
    * 测量高度
    * */
    private int measureHeight(int measureSpec){
        int result = 0;
        viewShouldHeight = (int) (scale *  bitmapH);
        int specMode = MeasureSpec.getMode(measureSpec);
        int specSize = MeasureSpec.getSize(measureSpec);
        if(specMode == MeasureSpec.EXACTLY){
            result = specSize;
        }else{ //其他的情况都给定这个值
            result = viewShouldHeight;
        }

        return result;
    }

    /*
    * 设置图片的url
    * */
    public void setImageUrl(String url){
        TDebug.d("wyl", "setImageUrl" );
        if(TextUtils.isEmpty(url)){
            return;
        }
        this.url = url;
        ImageRequestUtils.requestBitmap(getContext(), url, new ImageRequestUtils.OnRequestListener() {
            @Override
            public void onSuccess(Bitmap bitmap) {
                TDebug.d("wyl", "下载bitmap成功" + "  mIsAttachedToWindow:" + mIsAttachedToWindow + " added:" + added);
                if(mIsAttachedToWindow && !added){
                    setLargeBitmap(bitmap);

                }
            }

            @Override
            public void onFailed() {
            }
        });
    }

    public void setImageUrl(String url, int wdith, int height){
        bitmapH = height;
        bitmapW = wdith;
        setImageUrl(url);
    }

    @Override
    public void onAttachedToWindow() {
        mIsAttachedToWindow = true;
        setImageUrl(url);
        super.onAttachedToWindow();
    }


    @Override
    public void onDetachedFromWindow() {
        Picasso.with(getContext()).cancelRequest(this);
        mIsAttachedToWindow = false;
        if(bs != null && bs.length > 0){
            for (int i = 0; i < bs.length; i++){
               Bitmap  bitmap = bs[i];
                if(bitmap != null){
                    bitmap.recycle();
                }
            }
        }
        added = false;
        super.onDetachedFromWindow();
    }

}

```

