# Introduction

A material file is a `*.json` file that specifies the optical contrast values that are expected for various thicknesses of a specific material on a specific substrate. For example, the following material file specifies optical contrast values calculated for graphite/graphene on 90 nm silicon dioxide on a silicon substrate.

```
{
	"material"  : "HOPG on 90 nm SiO2",
	"threshold" : {
		"comment" : "Any pixel with a contrast value under this value will be set to zero and assumed to contain no relevant data.",
		"r" : 0.04993664667,
		"g" : 0.0688205,
		"b" : 0.08017303333
	},
	"comment" : "Each row of \"layers\" should be n_layers, thickness [m], r, g, b",
	"layers": [
		[1,  3.350000E-10, 7.950581E-02, 1.164617E-01, 1.410890E-01],
		[2,  8.100000E-10, 1.682133E-01, 2.593853E-01, 3.238369E-01],
		[3,  1.285000E-09, 2.922049E-01, 4.470709E-01, 5.521975E-01],
		[4,  1.760000E-09, 4.374985E-01, 6.644037E-01, 8.118163E-01],
		[5,  2.235000E-09, 6.064254E-01, 9.143403E-01, 1.105006E+00],
		[6,  2.710000E-09, 8.015585E-01, 1.200048E+00, 1.434053E+00],
		[7,  3.185000E-09, 1.025734E+00, 1.524902E+00, 1.801171E+00],
		[8,  3.660000E-09, 1.282072E+00, 1.892467E+00, 2.208442E+00],
		[9,  4.135000E-09, 1.574000E+00, 2.306487E+00, 2.657757E+00],
		[10, 4.610000E-09, 1.905274E+00, 2.770848E+00, 3.150744E+00]
	]
}
```

This specific file contains optical contrast values for between 1 and 10 layers of graphene. This file can be supplied to `Scan.py`, where it will be used to estimate the thickness of flakes in images.

# Generating a File

