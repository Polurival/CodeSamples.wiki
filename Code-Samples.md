## а как полностью убрать статус бар из сплеш стиля:

**<activity
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
или
<activity android:theme="@android:style/Theme.NoTitleBar
getActionBar().hide(); setSystemUiVisibility(View.SYSTEM_UI_FLAG_FULLSCREEN|View.SYSTEM_UI_FLAG_HIDE_NAVIGATION);**

## Как убрать ActionBar:

** ff<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar"> 
<item name="colorPrimary">@color/colorPrimary</item> 
<item name="colorPrimaryDark">@color/colorPrimaryDark</item> 
<item name="colorAccent">@color/colorAccent</item> </style>**