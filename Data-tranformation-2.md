We now need a new type of data that shows only the changes in the parliaments by counting only the people that have entered and left throughout history. We leave out the rest of the parliament. 

### group `Begin` and `End` and turn into array
In order to do this we have to look at our dataset get the `Beginjaar`, `Beginmaand` of each parliament member to see when people have started. Then we need to get the `Eindjaar` and `Eindmaand` to see when they have left. We first start to collect this information by using `.group()`

```javascript
// Group by Beginjaar and Beginmaand
const groupedDataBeginyear = d3.group(
            data,
            (d) => Math.floor((parseInt(d["Beginjaar"], 10) - 1815) / 15), // Group every 15 years starting from 1815
            (d) => d["Beginjaar"],
            (d) => d["Beginmaand"],
        );


// Group by Eindjaar en Eindmaand
        const groupedDataEndyear = d3.group(
            data,
            (d) => d["Eindjaar"],
            (d) => d["Eindmaand"],
        );

```
* In the `groupedDataBeginyear` we have created groups of 15 years. Then we continue grouping them by `Beginjaar` and then by `Beginmaand`.
* In the `groupedDataEndyear` we have created a group by sorting them by `Eindjaar` and then by `Eindmaand`. 

Because they return an internMap which we can't really modify and change the data with we turn them into an array.

```javascript
 // Convert the map to an array of objects and sort by Beginjaar
        const sortBeginyear = Array.from(
            groupedDataBeginyear,
            ([beginYear, monthsData]) => {
                const sortedMonthsData = Array.from(
                    monthsData,
                    ([beginMonth, persons]) => {
                        return {
                            Beginmaand: beginMonth,
                            children: persons,
                        };
                    },
                ).sort((a, b) => a.Beginmaand - b.Beginmaand);

                return {
                    Beginjaar: parseInt(beginYear, 10),
                    children: sortedMonthsData,
                };
            },
        ).sort((a, b) => a.Beginjaar - b.Beginjaar);
```
* In this code we have turned the internMap of `groupedDataBeginyear` into an array by using `Array.from()`. We then continue to take data from within and turn it into array until we reach the end which is `persons`. Each data turned to an array returns an array with objects.
* We sort this by Beginjaar
* We save the result to `sortBeginyear`

We do the same thing to `groupedDataEndyear`
```javascript 
// turn groupedDataEndyear internMap to an Array
        const sortEndYear = Array.from(
            groupedDataEndyear,
            ([endYear, monthsData]) => {
                const sortedMonthsData = Array.from(
                    monthsData,
                    ([endMonth, persons]) => {
                        return {
                            Beginmaand: getMonthName(parseInt(endMonth, 10)),
                            children: persons,
                        };
                    },
                );
                return {
                    Beginjaar: parseInt(endYear, 10),
                    children: sortedMonthsData,
                };
            },
        );
```
* Same thing we have done to `groupedDataEndyear`. 
* We save the result to `sortEndYear`

Moving on to the hardest part... 
### Merge `sortBeginyear` and `sortEndYear` together
Now that we have both arrays of `sortBeginyear` and `sortEndYear`, the next step is to merge these two together so for example, 1815 september needs to contain both members that begin and leave that month. Currently they are separated. To do that we map through both these arrays and create one new big array. 

We do this by mapping through `sortBeginyear` and add `sortEndYear` where the year and month are the same.

```javascript
        // merge sortBeginyear and sortEndYear by year and month
        const test = sortBeginyear.map((beginjaar) => {
            sortEndYear.map((endYear) => {
                if (beginjaar["Beginjaar"] === endYear["Beginjaar"]) {
                    // check if sortEndYear contains new months that do not exist in sortBeginyear and put these in filter array
                    let filter = endYear["children"].filter((months2) => {
                        return !beginjaar["children"].some(
                            (month1) =>
                                months2["Beginmaand"] === month1["Beginmaand"],
                        );
                    });

                    filter = filter.flat();

                    beginjaar["children"].map((beginmaand) => {
                        endYear["children"].map((endMonth) => {
                            // if months are the same between sortEndYear and sortBeginyear, merge them together and reassign beginmaand["children"]
                            if (
                                endMonth["Beginmaand"] ===
                                beginmaand["Beginmaand"]
                            ) {
                                beginmaand["children"] = [
                                    ...beginmaand["children"],
                                    ...endMonth["children"],
                                ];
                            }
                        });

                        return {
                            beginmaand: beginmaand,
                            children: beginmaand["children"],
                        };
                    });
                    // reassign beginjaar["children"] with beginjaar["children"] and filter to add these extra months for each year
                    beginjaar["children"] = [
                        ...beginjaar["children"],
                        ...filter,
                    ];
                }
            });

            return {
                Beginjaar: beginjaar["Beginjaar"],
                children: beginjaar["children"],
            };
        });
```

* First we compare `Beginjaar` of the `sortEndYear` and `sortBeginyear` when it's the same it does 2 things:
1. In the `filter` it looks if the `sortEndYear` has months that do not exist in `sortBeginyear`. It filters these into variable `filter` and reassigns `beginjaar["children"]` to both include `beginjaar["children"]` and `filter`.
2. If `sortEndYear` and `sortBeginyear` have the same months `beginmaand["children"]` will be reassigned to include both the months from `beginmaand["children"]` and `endMonth["children"]`.

This all returns an array with a bunch of objects.

### Add missing years 
Till now we have merged months that are the same into each other, we have also added new months that only exists in `sortEndYear`. The only thing thats missing is finding new years that only exists in `sortEndYear` and add this to the array.

```javascript
 // find if sortEndYear has years that are not included in sortBeginyear and save them in new array
        let newEndYears = sortEndYear.filter(
            (obj1) =>
                !sortBeginyear.some(
                    (obj2) => obj1["Beginjaar"] === obj2["Beginjaar"],
                ),
        );
```
* We use `.filter()` to the `sortEndYear` and compare `sortBeginyear` years to `sortEndYear` years. If they are not the same (so if `sortEndYear` contains years that do not exists in `sortBeginyear`) it will be saved to the variable `newEndYears`.

Now we have to add these new years tot the array `test`
```javascript
 // push these new years into array and sort them
        test.push(...newEndYears);
        test.sort((a, b) => {
            return a.Beginjaar - b.Beginjaar;
        });
```
* We use `.push()` to add `newEndYears` to the array
* Then we sort the array to `Beginjaar`

### Put array into groups
Our test array is now one long giant list of objects with the years and children. We need to put this back into groups of 15 years. 

```javascript
 // create groups of 15 after all sortEndYear and sortBeginyear has been succefully merged together. creates an internMap
        const grouping2 = d3.group(
            test,
            (d) => Math.floor((parseInt(d["Beginjaar"], 10) - 1815) / 15), // Group every 15 years starting from 1815
        );
```
* We use `.group()` on the `test` array and add the code above to group it into 15 years
* We save this into variable `grouping2`

### Turn back into array
Lastly we turn the grouping from an internMap back to an array.

```javascript
// turn internMap of grouping into an array
        const tweedeKamerData = Array.from(grouping2, ([Group, children]) => {
            return {
                group: nameGroupByYears(children),
                children: children,
            };
        });
```
* We use `Array.from` to turn `grouping2` into an array. It returns and array with property group that takes an function to turn the number of the group to the min and max range of the years that it hold in the `children`. And the `children` property that hold the children
* We save it to the variable `tweedeKamerData`
