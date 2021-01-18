
# OpenGL fix benchmarks

First benchmark on latest OpenJDK17 (2020.01.18) : 
- on linux ubuntu 64bits 20.04
- nvidia proprietary drivers 
- latest MapBench (1 thread, opengl pipeline, marlin renderer provided by openjdk)


## OpenJDK17 REF
```
Test                                         	Threads	Ops	Med	Pct95	Avg	StdDev	Min	Max
CircleTests.ser                              	1	60	53.854	56.813	54.142	1.676	50.927	57.994
EllipseTests-fill-false.ser                  	1	13	235.62	242.301	235.364	4.323	227.918	243.446
EllipseTests-fill-true.ser                   	1	13	242.391	246.259	242.127	3.013	236.018	246.33
LineWidthColorGridTest.ser                   	1	45	70.411	74.156	70.502	2.351	65.286	76.344
dc_boulder_2013-13-30-06-13-17.ser           	1	24	130.871	134.536	130.778	2.188	127.008	135.059
dc_boulder_2013-13-30-06-13-20.ser           	1	45	68.393	70.886	68.823	2.311	66.43	81.456
dc_shp_alllayers_2013-00-30-07-00-43.ser     	1	52	62.653	67.06	62.749	2.45	56.546	68.31
dc_shp_alllayers_2013-00-30-07-00-47.ser     	1	10	1737.733	1742.555	1737.671	3.569	1730.999	1743.711
dc_spearfish_2013-11-30-06-11-15.ser         	1	751	1.14	4.885	1.68	1.314	0.881	8.861
```
											
## OpenJDK17 PATCH
```
Test                                         	Threads	Ops	Med	Pct95	Avg	StdDev	Min	Max	GAIN
CircleTests.ser                              	1	75	42.542	43.296	41.313	2.152	35.475	44.037	23.79
EllipseTests-fill-false.ser                  	1	24	126.053	127.877	126.133	1.128	122.135	128.615	47.22
EllipseTests-fill-true.ser                   	1	20	152.74	156.653	153.166	1.896	149.949	157.147	36.39
LineWidthColorGridTest.ser                   	1	66	51.629	54.775	51.519	2.518	45.539	58.214	26.14
dc_boulder_2013-13-30-06-13-17.ser           	1	31	98.949	100.82	99.09	1.369	94.914	102.224	25.06
dc_boulder_2013-13-30-06-13-20.ser           	1	62	50.416	54.788	50.971	1.63	48.09	55.343	22.71
dc_shp_alllayers_2013-00-30-07-00-43.ser     	1	71	44.528	45.236	45.062	3.631	40.59	62.869	32.54
dc_shp_alllayers_2013-00-30-07-00-47.ser     	1	10	1205.281	1211.127	1206.208	3.393	1200.976	1212.182	30.50
dc_spearfish_2013-11-30-06-11-15.ser         	1	2786	1.115	5.185	2.069	1.64	0.834	9.402	-6.14
```

**Global result ~ 30 % gain**

Large fills (EllipseTests-fill tests) show huge gains ~ 35 to 50 % !