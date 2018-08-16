TableRow row= new TableRow(this);<br>
        TableRow.LayoutParams lp = new TableRow.LayoutParams(TableRow.LayoutParams.WRAP_CONTENT);<br>
        row.setLayoutParams(lp);<br>
        checkBox = new CheckBox(this);<br>
        tv = new TextView(this);<br>
        addBtn = new ImageButton(this);<br>
        addBtn.setImageResource(R.drawable.add);<br>
        minusBtn = new ImageButton(this);<br>
        minusBtn.setImageResource(R.drawable.minus);<br>
        qty = new TextView(this);<br>
        checkBox.setText("hello");<br>
        qty.setText("10");<br>
        row.addView(checkBox);<br>
        row.addView(minusBtn);<br>
        row.addView(qty);<br>
        row.addView(addBtn);<br>
        ll.addView(row,i);<br>