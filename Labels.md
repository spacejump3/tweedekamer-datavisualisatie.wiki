Currently our treemap doesn't have any labels so you can't see what you are clicking on. To change that we added the following code within the `createTreemap()` function.

```javascript
 const createTreemap = (data) => {
...
// create label
        visualisation
                .append("text")
                .text((d) => Object.values(d.data)[0])
                .attr("x", (d) => xScale(d.x0) + 10)
                .attr("y", (d) => yScale(d.y0) + 20);
        };
```

* In the `createTreemap()` function we `.append()` the text element to our page.
* The text element contains we get the `d` elements and it's property `data`. This property contains an object of all the `data` of of this particular data. We turn this object into an array with `Object.values()` and get the index of `[0]`. 

This is what we get so far:

<img width="300" alt="Screenshot 2024-01-16 at 10 52 35" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/a518dbb4-13cc-48da-937f-c386cb63a2da">
<img width="300" alt="Screenshot 2024-01-16 at 10 52 45" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/728c5276-d380-4308-871c-6278ce88d605">
<img width="300" alt="Screenshot 2024-01-16 at 10 52 57" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/8ee7c54a-612e-454d-a04f-51ba0b99f53e">
<img width="300" alt="Screenshot 2024-01-16 at 10 53 08" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/24d82ec4-a099-4fea-af48-118782ae2cf1">

* The range of years have the number of the group
* The years have the correct years
* The months are numbers
* The members have the name of their ID

The years are the only ones displayed correct. Now we need to do the following:
1. Members need to have their names displayed instead of their ID.
2. Months numbers need to be converted to their months name.
3. Group with range of years need to display their range of years.


### Display member name instead of id
In the previous code we have always get the index of `[0]` for each data. For the members that means the index of 0 is ID. All we need to do is when the members data show up, the index must be the name of the member. in this case the name of the member is at index `[12]`

```javascript
if (d.depth === 4) {
                    return Object.values(d.data)[12];
                } else {
                    return Object.values(d.data)[0];
                }
```

* When the `d.depth` is 4 (so when the data is of the members) get index `[12]`
* If not get index `[0]`

Also we now turn this into an function called `getLabel()`
```javascript
const getLabels = (d) => {
                if (d.depth === 4) {
                    return Object.values(d.data)[12];
                } else {
                    return Object.values(d.data)[0];
                }
            };
```
We will use this function for other parts of our project later.

### Convert number of month to month name
We had a really hard time finding a way to do this, so we found an existing solution online and used that:

Bron: [Medium.com - How to Convert a Month Number to a Month Name in JavaScript](https://javascript.plainenglish.io/javascript-convert-month-number-to-name-7f1466c4d6f7#:~:text=To%20convert%20a%20month%20number%20to%20a%20month%20name%2C%20create,a%20specified%20locale%20and%20options.&text=Our%20getMonthName()%20function%20takes,the%20month%20with%20that%20position.)

```javascript
 function getMonthName(monthNumber) {
            const date = new Date();
            date.setMonth(monthNumber - 1);
            return date.toLocaleString("nl-NL", { month: "long" });
        }
```

In our data transformation code we called this function with the numbers of each month as argument.
```javascript
Beginmaand: parseInt(beginMonth, 10) >>>>>>>>>>> Beginmaand: getMonthName(parseInt(beginMonth, 10))
```

### Group with range of years display their range of years
We need to change group numbers to range of years. Our dataset currently has all the ranges numbered from 0 to 16. We need to find a way to turn these numbers into the minimum and maximum available years in that group. 

We created a function and called that in our data transformation code for each `Group`.
```javascript
const tweedeKamerData = sortedResult.map(({ Group, children }) => {
            Group = nameGroupByYears(children);
```
we reassign `Group` to call the function `nameGroupByYears()` and give `children` as an argument. Children contains all the data from that group.

This is what the function `nameGroupByYears()` looks like:
```javascript
const nameGroupByYears = (children) => {
            let firstYear = children[0]["Beginjaar"];
            let lastYear = children[children.length - 1]["Beginjaar"];
            return `${firstYear} - ${lastYear}`;
        };
```

* It has a parameter of `children` which will be an array with objects containing all the years and it's data of that group
* In the `children` we find get the first object in the array and get property `Beginjaar`. This is the lowest year in that group. We assign it to the variable `firstYear`
* Then we access the `children` again and this time we have to find the last object in the array to get the highest year in that group. We use '[children.length - 1]' to get the last object in the array. Then we access the property `Beginjaar`. We assign this to the variable `lastyear`.
* The function returns a string `firstyear - lastyear`




