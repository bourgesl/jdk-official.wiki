# MapBench Demo

See video: 
<video width="800" height="426" controls>
  <source src="http://jmmc.fr/~bourgesl/share/20210118_143100.mp4" type="video/mp4">
</video>


# OpenGL fix - First benchmark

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


# OpenGL fix - Second benchmark

See full results: 
- [jdk17_ogl_1T_ref_2.log](results/jdk17_ogl_1T_ref_2.log "jdk17_ogl_1T_ref_2.log")
- [jdk17_ogl_1T_clemens_2.log](results/jdk17_ogl_1T_clemens_2.log "jdk17_ogl_1T_clemens_2.log")

## OpenJDK17 REF
```
TEST results:
Test                                         	Threads	Ops	Med	Pct95	Avg	StdDev	Min	Max	FPS(med)	TotalOps	Scale	[ms/op]
CircleTests.ser                              	1	101	31.974	35.623	32.547	1.432	30.901	35.914	31.276	101	2.000
EllipseTests-fill-false.ser                  	1	22	138.688	142.113	139.051	1.871	136.044	142.234	7.210	22	0.500
EllipseTests-fill-true.ser                   	1	20	153.494	155.001	153.546	0.968	151.893	155.259	6.515	20	0.286
LineWidthColorGridTest.ser                   	1	70	47.531	51.089	47.638	1.901	42.363	52.246	21.039	70	1.000
dc_boulder_2013-13-30-06-13-17.ser           	1	39	81.548	85.841	81.877	1.667	79.790	86.740	12.263	39	1.000
dc_boulder_2013-13-30-06-13-20.ser           	1	72	46.228	46.589	44.596	2.135	41.226	46.646	21.632	72	2.000
dc_shp_alllayers_2013-00-30-07-00-43.ser     	1	100	31.923	35.844	32.741	2.485	30.954	45.569	31.325	100	2.000
dc_shp_alllayers_2013-00-30-07-00-47.ser     	1	10	1202.185	1207.339	1202.572	3.161	1196.355	1208.197	0.832	10	0.125
dc_spearfish_2013-11-30-06-11-15.ser         	1	5569	0.564	4.673	1.192	1.375	0.512	8.047	1773.097	5569	10.000
dc_spearfish_2013-11-30-06-11-19.ser         	1	11324	0.247	3.643	0.629	1.040	0.221	6.750	4052.291	11324	20.000
dc_topp:states_2013-11-30-06-11-06.ser       	1	2792	2.502	6.911	2.885	2.031	0.593	10.067	399.682	2792	10.000
dc_topp:states_2013-11-30-06-11-07.ser       	1	5432	0.696	5.260	1.724	1.768	0.403	9.526	1436.031	5432	10.000
spiralTest-dash-false.ser                    	1	39	79.418	80.962	79.688	0.910	78.756	83.248	12.592	39	0.100
spiralTest-fill.ser                          	1	38	83.467	86.769	84.332	1.544	82.398	87.005	11.981	38	0.125
test_z_625k.ser                              	1	20	159.070	161.899	159.081	1.520	157.081	163.154	6.287	20	0.667

Scores:
Tests	15	15	
Threads	1	1	
Med	51.985	51.985	
Pct95	67.165	67.165	
FPS	521.603	521.603	
```

## OpenJDK17 PATCH
```
TEST results:
Test                                         	Threads	Ops	Med	Pct95	Avg	StdDev	Min	Max	FPS(med)	TotalOps	Scale	[ms/op]
CircleTests.ser                              	1	112	28.621	28.984	28.660	0.544	26.937	32.934	34.940	112	2.000
EllipseTests-fill-false.ser                  	1	34	90.481	95.224	91.350	2.018	89.286	96.344	11.052	34	0.500
EllipseTests-fill-true.ser                   	1	31	99.451	103.089	100.233	1.497	98.084	104.328	10.055	31	0.286
LineWidthColorGridTest.ser                   	1	97	38.095	41.653	37.553	2.351	32.189	43.250	26.250	97	1.000
dc_boulder_2013-13-30-06-13-17.ser           	1	49	64.990	68.743	65.176	1.513	63.034	69.215	15.387	49	1.000
dc_boulder_2013-13-30-06-13-20.ser           	1	92	33.219	36.031	33.432	1.266	31.621	36.805	30.103	92	2.000
dc_shp_alllayers_2013-00-30-07-00-43.ser     	1	120	25.572	29.798	26.265	2.239	23.475	37.346	39.105	120	2.000
dc_shp_alllayers_2013-00-30-07-00-47.ser     	1	10	856.585	863.280	856.880	3.899	851.243	865.445	1.167	10	0.125
dc_spearfish_2013-11-30-06-11-15.ser         	1	5599	0.539	4.726	1.173	1.401	0.495	8.375	1854.256	5599	10.000
dc_spearfish_2013-11-30-06-11-19.ser         	1	9033	0.244	4.227	0.727	1.232	0.217	8.051	4096.749	9033	20.000
dc_topp:states_2013-11-30-06-11-06.ser       	1	3139	1.793	5.835	2.399	1.816	0.519	9.974	557.839	3139	10.000
dc_topp:states_2013-11-30-06-11-07.ser       	1	5904	0.656	4.825	1.610	1.643	0.387	9.143	1523.619	5904	10.000
spiralTest-dash-false.ser                    	1	40	78.769	78.892	78.845	0.743	78.246	83.396	12.695	40	0.100
spiralTest-fill.ser                          	1	37	82.067	85.290	82.597	1.223	80.844	86.015	12.185	37	0.125
test_z_625k.ser                              	1	32	94.042	96.400	94.294	1.736	91.978	96.455	10.634	32	0.667

Scores:
Tests	15	15	
Threads	1	1	
Med	38.282	38.282	
Pct95	53.747	53.747	
FPS	549.069	549.069	
```

**Global score : ~ 25 % gain vs slowest (ref),  ~ 35 % gain vs fastest (opengl fix)**

