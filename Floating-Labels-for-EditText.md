Android floating labels were introduced in android design support library to display a floating label over EditText. Initially it acts as hint in EditText when the field is empty. When user start inputting the text, it starts animating by moving to floating label position.

**1. Add a dependency**

    compile 'com.android.support:design:23.0.1'

**2. TextInputLayout**

    <android.support.design.widget.TextInputLayout
           android:id="@+id/input_layout_name"
           android:layout_width="match_parent"
           android:layout_height="wrap_content">
 
        <EditText
            android:id="@+id/input_name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="@string/hint_name" />
 
    </android.support.design.widget.TextInputLayout>

**3. Validation**

    // findViewById for TextInputLayout
    TextInputLayout inputLayoutName = (TextInputLayout) findViewById(R.id.input_layout_name);
    
    // findViewById for EditText
    EditText inputName = (EditText) findViewById(R.id.input_name);

    // Register EditText for Text Change Event
    inputName.addTextChangedListener(new MyTextWatcher(inputName));

    // Class which extends TextWatcher for event of EditText 
    private class MyTextWatcher implements TextWatcher {
 
        private View view;
 
        private MyTextWatcher(View view) {
            this.view = view;
        }
 
        public void beforeTextChanged(CharSequence charSequence, int i, int i1, int i2) {
        }
 
        public void onTextChanged(CharSequence charSequence, int i, int i1, int i2) {
        }
 
        public void afterTextChanged(Editable editable) {
            switch (view.getId()) {
                case R.id.input_name:
                    validateName();
                    break;
            }
        }
    //validateName() method logic

    private boolean validateName() {
        if (inputName.getText().toString().trim().isEmpty()) {
            inputLayoutName.setError(getString(R.string.err_msg_name));
            requestFocus(inputName);
            return false;
        } else {
            inputLayoutName.setErrorEnabled(false);
        }
 
        return true;
    }

    // requestFocus method logic
    private void requestFocus(View view) {
        if (view.requestFocus()) {
            getWindow().setSoftInputMode(WindowManager.LayoutParams.SOFT_INPUT_STATE_ALWAYS_VISIBLE);
        }
    }


