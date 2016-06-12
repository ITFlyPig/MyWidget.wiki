```Java
        @Override
        public void onComplete(Object o) {
            JSONObject values = (JSONObject) o;
            //获取重要的token、open_id等
            String token = jsonObject.getString(Constants.PARAM_ACCESS_TOKEN);
            String expires = jsonObject.getString(Constants.PARAM_EXPIRES_IN);
            String openId = jsonObject.getString(Constants.PARAM_OPEN_ID);
            if (!TextUtils.isEmpty(token) && !TextUtils.isEmpty(expires)
                    && !TextUtils.isEmpty(openId)) {
                mTencent.setAccessToken(token, expires);
                mTencent.setOpenId(openId);
            }

            //转换得到QQToken并且保存
            Gson gson = new Gson();
            QQToken qqtoken = gson.fromJson(values.toString(), QQToken.class);
            QQUtils.writeTencentToken(qqtoken);
            
            //接下来就可以使用token去做别的操作

        }
```