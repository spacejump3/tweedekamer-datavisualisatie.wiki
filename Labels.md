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



