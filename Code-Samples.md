а как полностью убрать статус бар из сплеш стиля?
**<activity
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
или
<activity android:theme="@android:style/Theme.NoTitleBar
getActionBar().hide(); setSystemUiVisibility(View.SYSTEM_UI_FLAG_FULLSCREEN|View.SYSTEM_UI_FLAG_HIDE_NAVIGATION);**