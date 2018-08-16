
`TableLayout tl = (TableLayout) findViewById(R.id.SaleOrderLines);`
`TableRow tr = new TableRow(this);`
`tr.setLayoutParams(new TableRow.LayoutParams(TableRow.LayoutParams.FILL_PARENT, TableRow.LayoutParams.WRAP_CONTENT));`
`Button b = new Button(this);`
`b.setText("Dynamic Button");`
`b.setLayoutParams(new TableRow.LayoutParams(TableRow.LayoutParams.FILL_PARENT, TableRow.LayoutParams.WRAP_CONTENT));`
`tr.addView(b);`
`tl.addView(tr, new TableLayout.LayoutParams(TableLayout.LayoutParams.FILL_PARENT, TableLayout.LayoutParams.WRAP_CONTENT));`