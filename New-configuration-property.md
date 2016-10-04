### How to create a new configuration property

* in `dicts` package create enum with values for your property
```java
public enum WeightUnit {
    OZ, G
}
```

* in `entities/BCalcConf` create field contained default value for your new property and create getter and setter for this field
```java
...
private WeightUnit defWeightUnit;
...
...
public WeightUnit getDefWeightUnit() {
    return defWeightUnit;
}

public void setDefWeightUnit(WeightUnit defWeightUnit) {
    this.defWeightUnit = defWeightUnit;
}
```

* modify default constructor in `entities/BCalcConf`
```java
public BCalcConf() {
    ...
    this.defWeightUnit = WeightUnit.G;
}
```

* in `dbfile/FileDB` create constant string for your new property
```java
...
private static String strWeightUnit = "weightunit";
...
```

* modify `saveConfiguration(...)` method in `dbfile/FileDB`
```java
public static void saveConfiguration(BCalcConf conf, Context context) {
    ...
    String weightUnit = setCfgValue(strWeightUnit, conf.getDefWeightUnit().toString(), context);

    String confString = unit + cfgSep + useRefr + cfgSep + wort + cfgSep + primingSize +
            cfgSep + volUnit + cfgSep + temperature + cfgSep + tempUnit + cfgSep + weightUnit + cfgSep;

    SaveDBFileContent(context, confString);
}
```

* create method in `dbfile/FileDB` to read configuration value for your new property
```java
public static WeightUnit getDefaultWeightUnit(Context context) {
    Log.d("FileDB", "Read configuration default weight unit");
    WeightUnit weightUnit = WeightUnit.G;

    String content = ReadDBFileContent(context);
    String readUnit = getCfgValue(strWeightUnit, content);
    if (readUnit.length() > 0) {
        weightUnit = WeightUnit.valueOf(readUnit);
    }

    Log.d("FileDB", "Default weight unit is: " + weightUnit.toString());

    return weightUnit;
}
```

* to able to choose default value for your property on the settings screen add controls to layout of settings fragment in `res/layout/dialog_settings.xml`
```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="@dimen/padding_normal"
    android:showDividers="middle"
    android:gravity="center_vertical"
    android:divider="@drawable/empty_divider_vertical">

    <TextView
        android:text="@string/lbl_weight_unit"
        android:layout_height="wrap_content"
        android:layout_width="wrap_content"/>

    <Spinner
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:dropDownWidth="wrap_content"
        android:spinnerMode="dropdown"
        android:id="@+id/sp_default_weight_unit"
        android:entries="@array/weight_light_unit"></Spinner>
</LinearLayout>
```

* edit `fragments/FragmentSettings.java`
```java
...
Spinner spDefaultWeightUnit;
...
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    ...
    spDefaultWeightUnit = (Spinner) dialogview.findViewById(R.id.sp_default_weight_unit);
    ...
    ArrayAdapter<CharSequence> weightUnit = ArrayAdapter.createFromResource(getActivity(),
                R.array.weight_light_unit, android.R.layout.simple_spinner_item);
    WeightUnit weightDefUnit = WeightUnit.valueOf(AppConfiguration.getInstance().defaultSettings.getDefWeightUnit().toString());
    String valSelectedInWeightUnit = "";
    switch (weightDefUnit) {
        case OZ: valSelectedInWeightUnit = getActivity().getResources().getString(R.string.weight_unit_oz); break;
        case G: valSelectedInWeightUnit = getActivity().getResources().getString(R.string.weight_unit_g); break;
    }
    int spinnerWeightPosition = weightUnit.getPosition(valSelectedInWeightUnit);
    spDefaultWeightUnit.setSelection(spinnerWeightPosition);
    ...
    btnSettingsSave.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            ...
            WeightUnit defWeightUnit = WeightUnit.G;
            String weightUnit = spDefaultWeightUnit.getSelectedItem().toString();
            if (weightUnit.equals(getActivity().getResources().getString(R.string.weight_unit_oz))) {
                defWeightUnit = WeightUnit.OZ;
            }
            ...
            AppConfiguration.getInstance().defaultSettings.setDefWeightUnit(defWeightUnit);
            ...
            conf.setDefWeightUnit(defWeightUnit);
            ...
        }
    }
    ...
}
```
* modify place in your `code` when you want to use new configuration property
```java
...
Spinner spWeightUnit = new Spinner(getContext());
ArrayAdapter<CharSequence> spinnerArrayAdapter = ArrayAdapter.createFromResource(getContext(),
    R.array.weight_light_unit, android.R.layout.simple_spinner_item);
spWeightUnit.setAdapter(spinnerArrayAdapter);
WeightUnit defWeightUnit = WeightUnit.valueOf(AppConfiguration.getInstance().defaultSettings.getDefWeightUnit().toString());
String valSelectedWeightUnit = "";
switch (defWeightUnit) {
    case OZ: valSelectedWeightUnit = getActivity().getResources().getString(R.string.weight_unit_oz); break;
    case G: valSelectedWeightUnit = getActivity().getResources().getString(R.string.weight_unit_g); break;
}
int spinnerTempPosition = spinnerArrayAdapter.getPosition(valSelectedWeightUnit);
spWeightUnit.setSelection(spinnerTempPosition);
...
```