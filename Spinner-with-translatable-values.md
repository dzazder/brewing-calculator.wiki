## How to create Spinner with translatable values

* In `res/values/arrays.xml` create your values names for spinner and array contained these values:

```xml
<string name="sugar_type_corn_sugar">Corn sugar</string>
<string name="sugar_type_table_sugar">Table sugar</string>
<string name="sugar_type_dme">DME</string>
<string-array name="sugar_types">
    <item>@string/sugar_type_corn_sugar</item>
    <item>@string/sugar_type_table_sugar</item>
    <item>@string/sugar_type_dme</item>
</string-array>
```

* In others languages xml create translations for created array:

```xml
<string name="sugar_type_corn_sugar">Glukoza</string>
<string name="sugar_type_table_sugar">Cukier biały</string>
<string name="sugar_type_dme">Suchy ekstrakt słodowy</string>
<string-array name="sugar_types">
    <item>@string/sugar_type_corn_sugar</item>
    <item>@string/sugar_type_table_sugar</item>
    <item>@string/sugar_type_dme</item>
</string-array>
```

* Create your spinner:
    * in `res` file:
```xml
<Spinner
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:dropDownWidth="wrap_content"
    android:spinnerMode="dropdown"
    android:id="@+id/sp_temp_scale"
    android:entries="@array/temp_scale"></Spinner>
```
    * in code file
```java
Spinner spWeightUnit = new Spinner(getContext());
ArrayAdapter<CharSequence> spinnerArrayAdapter = ArrayAdapter.createFromResource(getContext(),
    R.array.weight_light_unit, android.R.layout.simple_spinner_item);
spWeightUnit.setAdapter(spinnerArrayAdapter);
```
