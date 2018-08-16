`TableRow row= new TableRow(this);`
        `TableRow.LayoutParams lp = new TableRow.LayoutParams(TableRow.LayoutParams.WRAP_CONTENT);`
        `checkBox = new CheckBox(this);`
        `tv = new TextView(this);`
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