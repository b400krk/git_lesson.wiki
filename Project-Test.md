# Test
* one
* two
* three

`package com.ksta.zh.ch.pz;`

`import java.util.ArrayList;`
`import java.util.List;`

`public class GenerateRandomAHV13 {`
	`static List<String> sList = new ArrayList<String>();`
	
	`public static void main(String[] args) {`
		`System.out.println(getList());`
	`}`

	`private static List<String> getList() {`
		`for (int i = 0; i < 1000; i++) {`
			`sList.add(createNumber());`
		`}`
		`return sList;`
	`}`

	`private static String createNumber() {`
		`Integer sub = 1;`
		`Integer total = 0;`
		`String ahv = "756" + "." + org.apache.commons.lang.RandomStringUtils.randomNumeric(4) + "." + org.apache.commons.lang.RandomStringUtils.randomNumeric(4) + "." + org.apache.commons.lang.RandomStringUtils.randomNumeric(1);`
		`for (char x : ahv.toCharArray()) {`
			`if (x != '.') {`
				`if (sub == 1) {`
					`total =  total + (sub * Character.getNumericValue(x));`
					`sub = 3;`
				`} else {`
					`total = total + (sub * Character.getNumericValue(x));`
					`sub = 1;`
				`}`
			`}`

		`}`
		`total = total % 10;`
		`total = 10 - total;`
		`ahv = ahv + total;`
		`return ahv;`
	`}`

`}`

Do you have a [question](https://www.google.ch/)?
