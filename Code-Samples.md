## а как полностью убрать статус бар из сплеш стиля:

**<activity
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
или
<activity android:theme="@android:style/Theme.NoTitleBar
getActionBar().hide(); setSystemUiVisibility(View.SYSTEM_UI_FLAG_FULLSCREEN|View.SYSTEM_UI_FLAG_HIDE_NAVIGATION);**

## Как убрать ActionBar:

** < style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar"> 
<item name="colorPrimary">@color/colorPrimary</item> 
<item name="colorPrimaryDark">@color/colorPrimaryDark</item> 
<item name="colorAccent">@color/colorAccent</item> </ style>**


## Обертка Cursor над list, для правильного доступа к большому объему данных:
public class DbList<T> extends AbstractList<T> {

  public interface Factory<T> {
    T get(Cursor cursor);
  }

  public static <T> List<T> create(Cursor cursor, Factory<T> factory) {
    return new DbList<>(cursor, factory);
  }

  private final Cursor cursor;
  private final Factory<T> factory;

  private DbList(Cursor cursor, Factory<T> factory) {
    this.cursor = cursor;
    this.factory = factory;
  }

  @Override
  @Nullable
  public T get(int location) {
    if (cursor != null && cursor.moveToPosition(location)) {
      return factory.get(cursor);
    }
    return null;
  }

  @Override
  public int size() {
    return cursor == null ? 0 : cursor.getCount();
  }

}
