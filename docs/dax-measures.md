# DAX Measures & Calculated Columns

All measures and calculated columns in the Production Build Analytics model, extracted from the Power BI project. Source data is a single table (`Master Tracking`, loaded from `ProductionAnalytics.xlsx`, sheet `Sheet1`); every other table is calculated.


## Master Tracking

### Measures (15)

**_CountUnits**

```dax
DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #])
```

**_B_Mean_startDate**

```dax
AVERAGEX(FILTER('Master Tracking', 'Master Tracking'[_Days between Act_Body_Start_Finish] <> BLANK()),'Master Tracking'[_Days between Act_Body_Start_Finish])
```

**_B_StdDev_startDate**

```dax
CALCULATE(STDEV.P('Master Tracking'[_Days between Act_Body_Start_Finish]), FILTER('Master Tracking','Master Tracking'[_Days between Act_Body_Start_Finish] <> BLANK()))
```

**_B_X-3a**

```dax
[_B_Mean_startDate]-3*[_B_StdDev_startDate]
```

**_B_X+3a**

```dax
[_B_Mean_startDate]+3*[_B_StdDev_startDate]
```

**Correlation Coefficient INV**

```dax
VAR Correlation_Table =
	    FILTER (
	        ADDCOLUMNS (
	            VALUES ( 'Master Tracking'[Unit #] ),
	            "Value_X", 'Master Tracking'[_nDays between_Body_Start_Finish],
	            "Value_Y", [_nDays between_Start_Finish]
	        ),
	        AND (
	            NOT ( ISBLANK ( [Value_X] ) ),
	            NOT ( ISBLANK ( [Value_Y] ) )
	        )
	    )
	VAR Count_Items =
	    COUNTROWS ( Correlation_Table )
	VAR Sum_X =
	    SUMX ( Correlation_Table, [Value_X] )
	VAR Sum_X2 =
	    SUMX ( Correlation_Table, [Value_X] ^ 2 )
	VAR Sum_Y =
	    SUMX ( Correlation_Table, [Value_Y] )
	VAR Sum_Y2 =
	    SUMX ( Correlation_Table, [Value_Y] ^ 2 )
	VAR Sum_XY =
	    SUMX ( Correlation_Table, [Value_X] * [Value_Y] )
	VAR Pearson_Numerator =
	    Count_Items * Sum_XY - Sum_X * Sum_Y
	VAR Pearson_Denominator_X =
	    Count_Items * Sum_X2 - Sum_X ^ 2
	VAR Pearson_Denominator_Y =
	    Count_Items * Sum_Y2 - Sum_Y ^ 2
	VAR Pearson_Denominator =
	    SQRT ( Pearson_Denominator_X * Pearson_Denominator_Y )
	RETURN
	    DIVIDE ( Pearson_Numerator, Pearson_Denominator )
```

**_nDays between_Start_Finish**

```dax
sum('Master Tracking'[_Days between_Start_Finish])
```

**_nDays between_Body_Start_Finish**

```dax
sum('Master Tracking'[_Days between Act_Body_Start_Finish])
```

**_NoHoursDelayed**

```dax
24*[Correlation Coefficient INV]
```

**_AVG_nDays_Body_Start2Finish**

```dax
AVERAGE('Master Tracking'[_Days between Act_Body_Start_Finish])
```

**Median Body Days**

```dax
MEDIAN('Master Tracking'[_Days between Act_Body_Start_Finish])
```

**_Count Total**

```dax
DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #])
```

**_Count Current Build**

```dax
CALCULATE( DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #]), FILTER('Master Tracking', 'Master Tracking'[Delivery Status] <> "5. Delivered"))
```

**_Count Completed Build**

```dax
DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #])
```

**_Count Not Released Build**

```dax
CALCULATE( DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #]), FILTER('Master Tracking', 'Master Tracking'[Delivery Status] == "1. Not Yet Released"))
```

### Calculated columns (32)

**_Delivery_Date_Unassigned**

```dax
IF(ISBLANK('Master Tracking'[Final Delivery Date ]), "NOT ASSIGNED", "ASSIGNED")
```

**Engine Build Date **

```dax
isDefault
	relationship: 3a1e26a0-baf1-4701-934a-b23e202f9c48
	defaultHierarchy: LocalDateTable_9f7f1f06-7927-472c-b32f-df49c3edd5d0.'Date Hierarchy'
```

**Factory Start Week **

```dax
isDefault
	relationship: 89cd55ce-9ca8-45a2-88c9-f948178bc642
	defaultHierarchy: LocalDateTable_c5869518-918b-4ddc-9676-bf31335ce32f.'Date Hierarchy'
```

**Released from Factory **

```dax
isDefault
	relationship: 4cad5d5c-c922-43b9-b008-495722648b90
	defaultHierarchy: LocalDateTable_8610b388-3753-4c67-9b88-13f788ec5bce.'Date Hierarchy'
```

**Arrived at Local Dealer **

```dax
isDefault
	relationship: a39d5bac-5aa8-45fe-b858-caf7606963be
	defaultHierarchy: LocalDateTable_0e4cd72f-35b0-4f1d-9023-9b83357af16a.'Date Hierarchy'
```

**Estimated Body Start Date**

```dax
isDefault
	relationship: 40a7ebcf-7fbb-4801-bad3-1e5992bddcb2
	defaultHierarchy: LocalDateTable_594a1b5b-f064-4aa7-88f8-f1737a144d85.'Date Hierarchy'
```

**Estimated Body Finish Date **

```dax
isDefault
	relationship: 067dfc83-893d-4f0a-a0c4-0e39c4fde679
	defaultHierarchy: LocalDateTable_8893c849-e985-4e81-a301-a144f83ed645.'Date Hierarchy'
```

**Actual Body Start Date**

```dax
isDefault
	relationship: a156a893-c47f-44bb-a369-bffae207fb35
	defaultHierarchy: LocalDateTable_57af91ff-7556-4eab-96f6-9cf6e074b152.'Date Hierarchy'
```

**Actual Body Finish Date **

```dax
isDefault
	relationship: e96f027c-29bb-4946-bdc4-a9b71a78658f
	defaultHierarchy: LocalDateTable_2f695556-b8e4-44ee-8bb5-9ff8db3be9c8.'Date Hierarchy'
```

**Ready for Pick-Up**

```dax
isDefault
	relationship: 128df2f7-946c-4e2d-9418-57df09795fba
	defaultHierarchy: LocalDateTable_c74c0515-ed8d-4af4-8b7b-01fdf2f8328f.'Date Hierarchy'
```

**Apply for Title & Reg**

```dax
isDefault
	relationship: fbe785dc-003e-4226-8949-6a1f94422baa
	defaultHierarchy: LocalDateTable_a05aa1fd-f648-4965-a42e-018ff41c53f9.'Date Hierarchy'
```

**Receive Plate & Registration **

```dax
isDefault
	relationship: 68510d20-b6f8-422d-b7c2-15d18f4d43b1
	defaultHierarchy: LocalDateTable_5a4af365-2430-401f-9ad1-fe9ab95d34fc.'Date Hierarchy'
```

**Date Schedule Signed **

```dax
isDefault
	relationship: 1eb9a02d-589e-4d84-8858-f00793270c40
	defaultHierarchy: LocalDateTable_adf5ceb7-bc22-4a5b-b5d2-43cc24af0ce2.'Date Hierarchy'
```

**Date COA Signed **

```dax
isDefault
	relationship: a086d90b-f70c-4553-b6a6-f1d20e1f5f36
	defaultHierarchy: LocalDateTable_5fb0cca6-525a-47f7-bb31-3994e6f88940.'Date Hierarchy'
```

**Drive Away Estimated Pick-Up Date **

```dax
isDefault
	relationship: b2a11fc5-8223-4b68-8639-e31c2ba3ea86
	defaultHierarchy: LocalDateTable_528fdeaf-059b-4f0d-ab3f-4d6c2b7f2521.'Date Hierarchy'
```

**Actual Drive Away Pick-Up Date **

```dax
isDefault
	relationship: 866efa39-211f-4d41-a3dd-54650e1b1b44
	defaultHierarchy: LocalDateTable_189a07eb-98a3-4443-a788-a891090a6c04.'Date Hierarchy'
```

**Estimated Delivery Date **

```dax
isDefault
	relationship: 02a727a7-9722-4199-bfed-001488e7216a
	defaultHierarchy: LocalDateTable_b8caebad-95c9-45cb-a1b8-89605cc243ed.'Date Hierarchy'
```

**Final Delivery Date **

```dax
isDefault
	relationship: 70e142ed-18b5-4322-aa02-5e7edc8f1207
	defaultHierarchy: LocalDateTable_64d56526-53f2-48e6-a3df-3bb001a1b585.'Date Hierarchy'
```

**_ind_bodyStartDate**

```dax
IF('Master Tracking'[Estimated Body Start Date].[Date] > NOW(), 1, 0)
```

**_Days between Est_Act Body Start**

```dax
DATEDIFF('Master Tracking'[Estimated Body Start Date],'Master Tracking'[Actual Body Start Date],DAY)
```

**_Approaching EDD**

```dax
var todayIs = IF( ISBLANK('Master Tracking'[Estimated Delivery Date ]), 0, DATEDIFF( 'Master Tracking'[Estimated Delivery Date ], TODAY(),DAY) )
	return -todayIs
```

**_OverBodyStartEst**

```dax
var todayIs = DATEDIFF(TODAY(), 'Master Tracking'[Estimated Body Start Date],DAY)
	return todayIs
```

**_OverBodyFinishEst**

```dax
var todayIs = DATEDIFF(TODAY(), 'Master Tracking'[Estimated Body Finish Date ],DAY)
	return todayIs
```

**_OverBodyFinishDate**

```dax
var todayIs = DATEDIFF('Master Tracking'[Actual Body Finish Date ], 'Master Tracking'[Estimated Body Finish Date ],DAY)
	return -todayIs
```

**_OverBodyStartDate**

```dax
var todayIs = DATEDIFF('Master Tracking'[Actual Body Start Date], 'Master Tracking'[Estimated Body Start Date],DAY)
	return -todayIs
```

**_OverBodyFinishDate_INV**

```dax
var todayIs = DATEDIFF('Master Tracking'[Actual Body Finish Date ], 'Master Tracking'[Estimated Body Finish Date ],DAY)
	return todayIs
```

**_OverBodyStartDate_INVERSE**

```dax
var todayIs = DATEDIFF('Master Tracking'[Actual Body Start Date], 'Master Tracking'[Estimated Body Start Date],DAY)
	return -todayIs
```

**_Days between Act_Body_Start_Finish**

```dax
DATEDIFF('Master Tracking'[Actual Body Start Date],'Master Tracking'[Actual Body Finish Date ],day)
```

**_Days between_Start_Finish**

```dax
DATEDIFF('Master Tracking'[Factory Start Week ],'Master Tracking'[Final Delivery Date ],day)
```

**__countRows**

```dax
1
```

**Dispatched from Factory**

```dax
isDefault
	relationship: 62a895b2-ddce-4b33-bf23-9fdad03aed57
	defaultHierarchy: LocalDateTable_291ee3c6-30ce-45ea-b5d3-e02d0561be25.'Date Hierarchy'
```

**Date Released**

```dax
isDefault
	relationship: 3761daca-61d7-4bf0-b9ef-9b1f256cd8e7
	defaultHierarchy: LocalDateTable_3f7970e0-9e78-48f1-99a2-5529b6f57c23.'Date Hierarchy'
```


## MT Calculations

### Measures (1)

**Correlation Coefficient**

```dax
VAR Correlation_Table =
	    FILTER (
	        ADDCOLUMNS (
	            VALUES ( 'MT Calculations'[Unit] ),
	            "Value_X", SUM('MT Calculations'[Days in BodyShop]),
	            "Value_Y", SUM('MT Calculations'[Days to Complete])
	        ),
	        AND (
	            NOT ( ISBLANK ( [Value_X] ) ),
	            NOT ( ISBLANK ( [Value_Y] ) )
	        )
	    )
	VAR Count_Items =
	    COUNTROWS ( Correlation_Table )
	VAR Sum_X =
	    SUMX ( Correlation_Table, [Value_X] )
	VAR Sum_X2 =
	    SUMX ( Correlation_Table, [Value_X] ^ 2 )
	VAR Sum_Y =
	    SUMX ( Correlation_Table, [Value_Y] )
	VAR Sum_Y2 =
	    SUMX ( Correlation_Table, [Value_Y] ^ 2 )
	VAR Sum_XY =
	    SUMX ( Correlation_Table, [Value_X] * [Value_Y] )
	VAR Pearson_Numerator =
	    Count_Items * Sum_XY - Sum_X * Sum_Y
	VAR Pearson_Denominator_X =
	    Count_Items * Sum_X2 - Sum_X ^ 2
	VAR Pearson_Denominator_Y =
	    Count_Items * Sum_Y2 - Sum_Y ^ 2
	VAR Pearson_Denominator =
	    SQRT ( Pearson_Denominator_X * Pearson_Denominator_Y )
	RETURN
	    DIVIDE ( Pearson_Numerator, Pearson_Denominator )
```

### Calculated columns (4)

**FactoryStart**

```dax
isDefault
	relationship: dbc6001e-dec0-4829-bfea-1519ebc47cdc
	defaultHierarchy: LocalDateTable_34a9023c-11f2-4ab9-9878-bfcdfce606d3.'Date Hierarchy'
```

**Body Start**

```dax
isDefault
	relationship: 5582398f-2d0d-4b69-ac18-70839961f2ed
	defaultHierarchy: LocalDateTable_1a4e32d8-913a-4964-b4f1-42bde1f7ed1d.'Date Hierarchy'
```

**Body Finish**

```dax
isDefault
	relationship: 5d080fb7-ece5-4b8e-a552-dec735dee393
	defaultHierarchy: LocalDateTable_e4abb35f-7f4b-4709-95d3-9c7ae566bde3.'Date Hierarchy'
```

**Final Delivery**

```dax
isDefault
	relationship: d977d02e-d0be-4523-a33a-ef460d3ccfe3
	defaultHierarchy: LocalDateTable_1821bc62-78d4-4c97-9b07-436ce2a9cb58.'Date Hierarchy'
```


## _Rollup Build

### Measures (52)

**_AVG Factory Build**

```dax
VAR A = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build',not('_Rollup Build'[Status] == "Delivered") && not(ISBLANK('_Rollup Build'[Factory Build]))))
	return ROUND(A,0)
```

**_AVG Dispatched from Factory**

```dax
var b = CALCULATE(AVERAGE([Dispatched from Factory]),FILTER('_Rollup Build','_Rollup Build'[Dispatched from Factory]>=0 && NOT('_Rollup Build'[Status]=="5. Delivered")))
	return ROUND(b,0)
```

**_AVG Arrived at Dealer**

```dax
var c = CALCULATE(AVERAGE([Arrived at Dealer]), FILTER('_Rollup Build','_Rollup Build'[Arrived at Dealer] >= 0&& NOT('_Rollup Build'[Status]=="Delivered")))
	RETURN ROUND(c,0)
```

**_AVG Released to BodyShop**

```dax
CALCULATE(AVERAGE([Released to BodyShop]), FILTER('_Rollup Build', '_Rollup Build'[Released to BodyShop] >= 0&& NOT('_Rollup Build'[Status]=="Delivered")))
```

**_AVG Body Start**

```dax
CALCULATE(AVERAGE([Body Start]), FILTER('_Rollup Build','_Rollup Build'[Body Start] >=0 ||NOT( '_Rollup Build'[Status]=="5.Delivered")))
```

**_AVG Body Finish**

```dax
CALCULATE(AVERAGE([Days Body Finish]), FILTER('_Rollup Build','_Rollup Build'[Days Body Finish] >= 0 && NOT('_Rollup Build'[Status]=="Delivered")))
```

**_AVG Ready for Pickup**

```dax
CALCULATE(AVERAGE([Ready for Pickup]), FILTER('_Rollup Build', '_Rollup Build'[Ready for Pickup] >= 0&& NOT('_Rollup Build'[Status]=="Delivered")))
```

**_AVG Actual Drive Away**

```dax
CALCULATE(AVERAGE([Actual Drive Away]), FILTER('_Rollup Build','_Rollup Build'[Actual Drive Away] >= 0 && NOT('_Rollup Build'[Status]=="Delivered")))
```

**_AVG Final Delivery**

```dax
CALCULATE(AVERAGE([Final Delivery]), FILTER('_Rollup Build', '_Rollup Build'[Final Delivery] >= 0 && NOT('_Rollup Build'[Status]=="Delivered")))
```

**__Diffs T_bodyFinish**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Days Body Finish]), ALL('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**__Diffs T_bodyFinish_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Days Body Finish]), ALL('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**_AVG Current Body Finish**

```dax
CALCULATE(AVERAGE([Days Body Finish]), FILTER('_Rollup Build','_Rollup Build'[Days Body Finish] >= 0 && ISBLANK('_Rollup Build'[Final Delivery])))
```

**%BODY START CHANGE**

```dax
VAR totalbody = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5.Delivered")))
	--return IF( ISBLANK(currentbody ), "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**__Diffs T_bodyStart**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Body Start]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**%BODY FINISH CHANGE**

```dax
VAR totalbody =  CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**__Diffs T_bodyStart_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Body Start]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**%FACTORY BUILD**

```dax
VAR totalbody =  CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**%DISPATCHED**

```dax
VAR totalbody =  CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	--return IF( ISBLANK(currentbody ), "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1))-1)
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**%ARRIVED**

```dax
VAR totalbody = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "Delivered")))
	--return IF( ISBLANK(currentbody ), "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1))-1)
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**%RELEASED**

```dax
VAR totalbody = CALCULATE(AVERAGE('_Rollup Build'[Released to BodyShop]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Released to BodyShop]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "Delivered")))
	--return IF( ISBLANK(currentbody ), "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**%DRIVEAWAY**

```dax
VAR totalbody = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), ALL('_Rollup Build'))
	var currentbody = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "Delivered")))
	--return IF( ISBLANK(currentbody ), "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1))
	var results =  IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**%READYFORPICKUP**

```dax
VAR totalbody = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), ALL('_Rollup Build'))
	var currentbody_a = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "Delivered")))
	var currentbody = if(currentbody_a == 0, 0, currentbody_a)
	--return IF( ISBLANK(currentbody ) || currentbody == 0, "...", ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, -1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**__Diffs T_FBuild_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Factory Build]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**__Diffs T_factoryBuild**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Factory Build]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(45),UNICHAR(61)), UNICHAR(43)))
```

**__Diffs T_dispatchedFactory**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Dispatched from Factory]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**__Diffs T_dispatchedFactory_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Dispatched from Factory]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**__Diffs T_arrivedDealer**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Arrived at Dealer]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**__Diffs T_arrivedDealer_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Arrived at Dealer]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**__Diffs T_ready4Pickup**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Ready For Pickup]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**__Diffs T_ready4Pickup_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Ready For Pickup]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**__Diffs T_driveaway_FONT**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Actual Drive Away]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

**__Diffs T_driveaway**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Actual Drive Away]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**_Sum Of Average**

```dax
AVERAGE('_Rollup Build'[Actual Drive Away])+AVERAGE('_Rollup Build'[Arrived at Dealer]) + AVERAGE('_Rollup Build'[Body Start]) + AVERAGE('_Rollup Build'[Days Body Finish]) 
	+ AVERAGE( '_Rollup Build'[Dispatched from Factory]) + AVERAGE('_Rollup Build'[Factory Build]) +  AVERAGE('_Rollup Build'[Final Delivery])
	 + AVERAGE('_Rollup Build'[Ready for Pickup]) + AVERAGE('_Rollup Build'[Released to BodyShop])
```

**__Days Diff Factory Build**

```dax
var a = [_AVG Factory Build]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Factory Build]), "#")
	var t = round(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Dispatch From Factory**

```dax
var a = [_AVG Dispatched from Factory]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Dispatched from Factory]), "#")
	var t = round(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Arrived at Delear**

```dax
var a = [_AVG Arrived at Dealer]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Arrived at Dealer]), "#")
	var t = ROUND(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Body Start**

```dax
var a = [_AVG Body Start]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Body Start]), "#")
	var t = ROUND(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Body Finish**

```dax
var a = [_AVG Body Finish]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Days Body Finish]), "#")
	var t = ROUND(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Ready for Pickup**

```dax
var a = [_AVG Ready for Pickup]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Ready for Pickup]), "#")
	var t = ROUND(a-b,0)
	var s = if(t>0, UNICHAR(43), BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**__Days Diff Drive Away**

```dax
var a =[_AVG Actual Drive Away]
	var b = FORMAT(AVERAGE('_Rollup TOTAL AVG Build'[Actual Drive Away]), "#")
	var t = ROUND(a-b,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	return IF(ISBLANK(a),UNICHAR(8210), CONCATENATE(s,t))
```

**_countUnitsMore**

```dax
DISTINCTCOUNTNOBLANK('_Rollup Build'[Unit])
```

**_Diffs Total AVG**

```dax
if([__Days Diff Factory Build]=="...",0,[__Days Diff Factory Build])
	+if([__Days Diff Dispatch From Factory]=="...",0,[__Days Diff Dispatch From Factory])
	+if([__Days Diff Arrived at Delear]=="...",0,[__Days Diff Arrived at Delear])
	+ if([__Days Diff Body Start]=="...",0,[__Days Diff Body Start])
	+if([__Days Diff Body Finish]=="...",0,[__Days Diff Body Finish])
	+if([__Days Diff Ready for Pickup]=="...", 0, [__Days Diff Ready for Pickup])
	+if([__Days Diff Drive Away]=="...", 0, [__Days Diff Drive Away])
```

**_% Total New Builds**

```dax
var a = if([%FACTORY BUILD]=="...", 0, [%FACTORY BUILD])
	var b = if([%DISPATCHED]=="...", 0, [%DISPATCHED])
	var c = if([%ARRIVED]=="...", 0, [%ARRIVED])
	var d = if([%BODY START CHANGE]=="...", 0, [%BODY START CHANGE])
	var e = if([%BODY FINISH CHANGE]=="...", 0, [%BODY FINISH CHANGE])
	var f = if([%READYFORPICKUP]=="...", 0, [%READYFORPICKUP])
	var g = if([%DRIVEAWAY]=="...", 0, [%DRIVEAWAY])
	return ROUND(a,2) + ROUND(b,2) + ROUND(c,2) + ROUND(d,2) + ROUND(e,2) + ROUND(f,2) + ROUND(g,2)
```

**_Total Build Days**

```dax
IF(ISBLANK('_Rollup Build'[Total Build Days]), "Incomplete", [Totall Build Days])
```

**Total Build Days_m**

```dax
IF(ISBLANK(AVERAGE([Total Build Days])), "Incomplete", AVERAGE([Total Build Days]))
```

**_Total per Unit**

```dax
var a= [_AVG Factory Build]
	var b = [_AVG Dispatched from Factory]
	var c = [_AVG Arrived at Dealer]
	var d = [_AVG Body Start]
	var e = [_AVG Body Finish]
	var f = [_AVG Ready for Pickup]
	var g = [_AVG Actual Drive Away]
	return a+b+c+d+e+f+g
```

**_ADiff**

```dax
var p = CALCULATE([_Total per Unit], FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered"))) - '_Static Rollup Build'[_STotal per Unit]
	var t = ROUND(p,0)
	var s = IF(t>0, UNICHAR(43),BLANK())
	 return IF( ISBLANK([_AVG Factory Build]), "...", IF(ISBLANK(s), t, CONCATENATE(s,t)))
```

**_ADiff AVG Days_ARROW**

```dax
var bodyFinish_all_1 = '_Static Rollup Build'[_STotal per Unit]
	var daysFinish_current_1 = CALCULATE([_Total per Unit], FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**_ADiff AVG Days_FONT**

```dax
var bodyFinish_all_1 = '_Static Rollup Build'[_STotal per Unit]
	var daysFinish_current_1 = CALCULATE([_Total per Unit], FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( bodyFinish_all < daysFinish_current, "Red", "Green"))
```

**_ADiff%**

```dax
VAR totalbody =  '_Static Rollup Build'[_STotal per Unit]
	var currentbody = CALCULATE([_Total per Unit], FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var results = IF( ISBLANK(currentbody ), "...", IF(currentbody == 0, 1, ( DIVIDE(format(currentbody,"#"),format(totalbody,"#"),1)-1)))
	return if(results== "...",results, ROUND(results,5))
```

**_ADiff AVG Days_UpDown**

```dax
var bodyFinish_all_1 = '_Static Rollup Build'[_STotal per Unit]
	var daysFinish_current_1 = CALCULATE([_Total per Unit], FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(45),UNICHAR(61)), UNICHAR(43)))
```

**__Diffs T_factoryBuild_**

```dax
var bodyFinish_all_1 = CALCULATE(AVERAGE('_Rollup TOTAL AVG Build'[Factory Build]), all('_Rollup TOTAL AVG Build'))
	var daysFinish_current_1 = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', '_Rollup Build'[Status] <> "5. Delivered"))
	var bodyFinish_all = ROUND(bodyFinish_all_1,0)
	var daysFinish_current = ROUND(daysFinish_current_1,0)
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

### Calculated columns (19)

**__Diffs bodyFinish**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), FILTER('_Rollup Build', '_Rollup Build'[Days Body Finish]>0))
	var daysFinish = '_Rollup Build'[Days Body Finish]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__FontColorBodyFinish**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Days Body Finish]), FILTER('_Rollup Build', '_Rollup Build'[Days Body Finish]>0))
	var daysFinish = [Days Body Finish]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__Diffs factoryBuild**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', '_Rollup Build'[Factory Build]>0))
	var daysFinish = '_Rollup Build'[Factory Build]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__Diffs actualDriveAway**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), FILTER('_Rollup Build', '_Rollup Build'[Actual Drive Away]>0))
	var daysFinish = '_Rollup Build'[Actual Drive Away]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__Diffs arrivedAtDealer**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), FILTER('_Rollup Build', '_Rollup Build'[Arrived at Dealer]>0))
	var daysFinish = '_Rollup Build'[Arrived at Dealer]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__Diffs bodyStart**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), FILTER('_Rollup Build', '_Rollup Build'[Body Start]>0))
	var daysFinish = '_Rollup Build'[Body Start]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**Total Days per Unit**

```dax
var totalbuild = AVERAGE([Actual Drive Away]) + AVERAGE([Arrived at Dealer]) + AVERAGE([Body Start]) + AVERAGE([Days Body Finish]) + AVERAGE([Dispatched from Factory]) + AVERAGE([Factory Build]) + AVERAGE([Ready for Pickup])
	return totalbuild
```

**__FontColorBodyStart**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Body Start]), FILTER('_Rollup Build', '_Rollup Build'[Body Start]>0))
	var daysFinish = [Body Start]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorFactoryBuild**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Factory Build]), FILTER('_Rollup Build', '_Rollup Build'[Factory Build]>0))
	var daysFinish = [Factory Build]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorDispatchedFactory**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), FILTER('_Rollup Build', '_Rollup Build'[Dispatched from Factory]>0))
	var daysFinish = [Dispatched from Factory]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorArrivedDealer**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Arrived at Dealer]), FILTER('_Rollup Build', '_Rollup Build'[Arrived at Dealer]>0))
	var daysFinish = [Arrived at Dealer]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorReleasedBody**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Released to BodyShop]), FILTER('_Rollup Build', '_Rollup Build'[Released to BodyShop]>0))
	var daysFinish = [Released to BodyShop]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorReadyPickup**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), FILTER('_Rollup Build', '_Rollup Build'[Ready for Pickup]>0))
	var daysFinish = [Ready for Pickup]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorDriveAway**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Actual Drive Away]), FILTER('_Rollup Build', '_Rollup Build'[Actual Drive Away]>0))
	var daysFinish = [Actual Drive Away]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__FontColorFinalDelivery**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Final Delivery]), FILTER('_Rollup Build', '_Rollup Build'[Final Delivery]>0))
	var daysFinish = [Final Delivery]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, "Green", "Red"))
	--RETURN IF([APTrxAmt YoY%] < 0,"Red", "Black")
```

**__Diffs Dispatched**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Dispatched from Factory]), FILTER('_Rollup Build', '_Rollup Build'[Dispatched from Factory]>0))
	var daysFinish = '_Rollup Build'[Dispatched from Factory]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__Diffs Ready**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Ready for Pickup]), FILTER('_Rollup Build', '_Rollup Build'[Ready for Pickup]>0))
	var daysFinish = '_Rollup Build'[Ready for Pickup]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**__Diffs final**

```dax
var bodyFinish = CALCULATE(AVERAGE('_Rollup Build'[Final Delivery]), FILTER('_Rollup Build', '_Rollup Build'[Final Delivery]>0))
	var daysFinish = '_Rollup Build'[Final Delivery]
	return IF(ISBLANK(daysFinish), BLANK(), IF( daysfinish < bodyFinish, UNICHAR(11167), UNICHAR(11165)))
```

**Total per Unit**

```dax
var a= [_AVG Factory Build]
	var b = [_AVG Dispatched from Factory]
	var c = [_AVG Arrived at Dealer]
	var d = [_AVG Body Start]
	var e = [_AVG Body Finish]
	var f = [_AVG Ready for Pickup]
	var g = [_AVG Actual Drive Away]
	return a+b+c+d+e+f+g
```


## _Rollup TOTAL AVG Build

### Measures (9)

**finaldel**

```dax
CALCULATE(AVERAGE([Final Delivery]), FILTER('_Rollup TOTAL AVG Build', '_Rollup TOTAL AVG Build'[Final Delivery] > -1))
```

**dispFactory**

```dax
CALCULATE(AVERAGE([Dispatched from Factory]), FILTER('_Rollup TOTAL AVG Build', '_Rollup TOTAL AVG Build'[Dispatched from Factory] > -1))
```

**Sum Of Average**

```dax
AVERAGE('_Rollup TOTAL AVG Build'[Actual Drive Away])+AVERAGE('_Rollup TOTAL AVG Build'[Arrived at Dealer]) + AVERAGE('_Rollup TOTAL AVG Build'[Body Start]) + AVERAGE('_Rollup TOTAL AVG Build'[Days Body Finish]) 
	+ AVERAGE( '_Rollup TOTAL AVG Build'[Dispatched from Factory]) + AVERAGE('_Rollup TOTAL AVG Build'[Factory Build]) +  AVERAGE('_Rollup TOTAL AVG Build'[Final Delivery])
	 + AVERAGE('_Rollup TOTAL AVG Build'[Ready for Pickup]) + AVERAGE('_Rollup TOTAL AVG Build'[Released to BodyShop])
```

**Total Days**

```dax
DIVIDE(sum('_Rollup TOTAL AVG Build'[Total]),DISTINCTCOUNTNOBLANK([Unit]),1)
```

**_Count All**

```dax
DISTINCTCOUNTNOBLANK('Master Tracking'[Unit #])
```

**_Diff AVG Days**

```dax
var CurrentBuild =CALCULATE(AVERAGE('_Rollup Build'[Total Build Days]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var AllBuilds = AVERAGE('_Rollup TOTAL AVG Build'[Total])
	return CurrentBuild-AllBuilds
```

**_Diff Font AVG Days**

```dax
var CurrentBuild =CALCULATE(AVERAGE('_Rollup Build'[Total Build Days]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var AllBuilds = AVERAGE('_Rollup TOTAL AVG Build'[Total])
	return IF(ISBLANK(CurrentBuild), BLANK(), IF( CurrentBuild <= AllBuilds, if( CurrentBuild= AllBuilds, "Black", "Green"), "Red"))
```

**_Diff AVG Days_ARROW**

```dax
var daysFinish_current =CALCULATE(AVERAGE('_Rollup Build'[Total Build Days]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var bodyFinish_all = AVERAGE('_Rollup TOTAL AVG Build'[Total])
	return IF(ISBLANK(daysFinish_current), "...", IF( daysFinish_current <= bodyFinish_all, IF(daysFinish_current< bodyFinish_all, UNICHAR(11167),UNICHAR(11166)), UNICHAR(11165)))
```

**_Diff AVG Days_Font**

```dax
var daysFinish_current =CALCULATE(AVERAGE('_Rollup Build'[Total Build Days]), FILTER('_Rollup Build', NOT('_Rollup Build'[Status] == "5. Delivered")))
	var bodyFinish_all = AVERAGE('_Rollup TOTAL AVG Build'[Total])
	return IF(ISBLANK(daysFinish_current), BLANK(), IF( daysFinish_current <= bodyFinish_all, if( daysFinish_current= bodyFinish_all, "Black", "Green"), "Red"))
```

### Calculated columns (1)

**Factory Start Date**

```dax
isDefault
	relationship: 6296c103-f5ea-43fe-aca0-dde11fa39c4f
	defaultHierarchy: LocalDateTable_90cdd694-22ba-49b6-bb00-5be9631dd585.'Date Hierarchy'
```


## _Static Rollup Build

### Measures (1)

**_STotal per Unit**

```dax
var a= AVERAGE([Actual Drive Away])
	var b = AVERAGE([Dispatched from Factory])
	var c = AVERAGE([Arrived at Dealer])
	var d = AVERAGE([Body Start])
	var e = AVERAGE([Days Body Finish])
	var f = AVERAGE([Ready for Pickup])
	var g = AVERAGE([Factory Build])
	return a+b+c+d+e+f+g
```

### Calculated columns (1)

**Factory Start Date**

```dax
isDefault
	relationship: 51152d8e-42ea-40bd-bf1b-308fca567461
	defaultHierarchy: LocalDateTable_605387cd-5b04-4042-aabd-94132f4b14de.'Date Hierarchy'
```


## Normal Distribution

### Measures (1)

**f(x)**

```dax
EXP((VALUES('Normal Distribution'[X])-'Master Tracking'[_B_Mean_startDate])^2/(2*'Master Tracking'[_B_StdDev_startDate]^2)*-1)/(SQRT(2*pi())*'Master Tracking'[_B_StdDev_startDate])
```

### Calculated columns (1)

**z**

```dax
('Normal Distribution'[x]-[_B_Mean_startDate]/[_B_StdDev_startDate])
```


## Calendar_build

### Calculated columns (1)

**Date**

```dax
isDefault
	relationship: 754a2df4-8016-4f29-a149-91befcafa6c6
	defaultHierarchy: LocalDateTable_eae20763-3438-4d82-873e-d801b7249982.'Date Hierarchy'
```
