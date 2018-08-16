`TableRow row= new TableRow(this);`<br>
        `TableRow.LayoutParams lp = new TableRow.LayoutParams(TableRow.LayoutParams.WRAP_CONTENT);`<br>
        `checkBox = new CheckBox(this);`<br>
        `tv = new TextView(this);`<br>
        `addBtn = new ImageButton(this);`
        `addBtn.setImageResource(R.drawable.add);`
        `minusBtn = new ImageButton(this);`
        `minusBtn.setImageResource(R.drawable.minus);`
        `qty = new TextView(this);`
        `checkBox.setText("hello");`
        `qty.setText("10");`
        `row.addView(checkBox);`
        `row.addView(minusBtn);`
        `row.addView(qty);`
        `row.addView(addBtn);`
        `ll.addView(row,i);`