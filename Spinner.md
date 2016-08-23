Welcome to the Material-Design wiki!

# How to Make Material Design Android Spinner

**1. Add a dependency**

`compile 'com.weiwangcn.betterspinner:library-material:1.1.0' `


in your project build.gradle file.

**2. XML Layout File**
    
    ` <com.weiwangcn.betterspinner.library.material.MaterialBetterSpinner
            android:id="@+id/android_material_design_spinner"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Material Design Spinner"
            android:textColorHint="#05ab9a"
            app:met_floatingLabel="highlight" />`

**3. Java Activity File**

    `String[] SPINNERLIST = {"City 1", "City 2", "City 3", "City 4"};`
    `ArrayAdapter<String> arrayAdapter = new ArrayAdapter<String>(this,R.layout.simple_dropdown_item_1line, SPINNERLIST);`
    `MaterialBetterSpinner materialDesignSpinner = (MaterialBetterSpinner)findViewById(R.id.android_material_design_spinner);`
    `materialDesignSpinner.setAdapter(arrayAdapter);`


