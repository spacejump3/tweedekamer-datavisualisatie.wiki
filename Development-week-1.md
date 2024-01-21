# Week 1

## Data transformation (tuesday 09-01-2024)
This week we have transformed the data from the dataset to make it work in our tree map visualisation. We transformed it so that we can see each working member of parliament throughout different years. This is how we did it.

### First we change the property name `Naam (Uit personen))` to `Naam`

First we get the data in JSON format and save it to the variable `data`.
``` javascript
        const data = await d3.json('TweedeKamer_perioden.json');
```
`data` contains an array with objects of all members of the parliament throughout the year. 

We iterate over the data to change the name.
``` javascript
        // Iterate through each object in the array
        for (var i = 0; i < data.length; i++) {
            if ('Naam (Uit personen))' in data[i]) {
                // Create a new key and assign the value of the old key
                data[i].Naam = data[i]['Naam (Uit personen))'];
                // Delete the old key
                delete data[i]['Naam (Uit personen))'];
            }
        }

        const groupedDataBeginjaar = d3.group(data, (d) => d['Beginjaar']);

```
We iterate over the data and create a new property called `Naam` and assign to it the value of `Naam (Uit personen))`. Then we delete the old property `Naam (Uit personen))`

### Group data by `Beginjaar`
To get data that is sorted by year, we group the data by `Beginjaar`, this shows when a certain member of parliament has **started** working in the parliament. (later we will compare it to their `Eindjaar`)

To do this quickly, we use D3 `.group()` method. 
`.group()` takes in a few parameters: array with objects, 1 (or more) function(s). It returns a internMap that sorts the array with objects depending on a property defined in the function. In this case we use it to sort `data`.

```javascript
const groupedDataBeginjaar = d3.group(data, (d) => d['Beginjaar']);
```
Here we use the `.group()` method and give `data` as a argument. The second argument is a function to group the data based on the property `Beginjaar`. The `.group()` method takes in all the unique values of `Beginjaar` and sorts all the objects based on it. We save the result to the variable `groupedDataBeginjaar`.
This is what it returns:
<img width="366" alt="Screenshot 2024-01-09 at 22 32 45" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/50d4c845-9a37-42d8-bace-d4b9f9239d39">


### Convert internMap to Array
Because we can't use array methods on an internMap, we convert the internMap to an Array.

```javascript
// Convert the map to an array of objects and sort by Beginjaar
        const sortedResultBeginjaar = Array.from(
            groupedDataBeginjaar,
            ([beginYear, persons]) => {
                return {
                    Beginjaar: parseInt(beginYear, 10),
                    Persons: persons,
                };
            }
        ).sort((a, b) => a.Beginjaar - b.Beginjaar);
```
We use `Array.from()` method to convert it to an array. And create an array with objects with properties `Beginjaar` and `Persons`. Then we sort the years from ascending order. 

### Calculate members active years by `Beginjaar` and `Eindjaar`
Now we have to calculate which persons where active members in the parliaments in which year. We do this by comparing the `Beginjaar` to the `Eindjaar` and everything in between are their active years that has to be saved in a new array with objects.

```javascript
 let accumulatedPersons = [];
        const finalResult = sortedResultBeginjaar.map(
            ({ Beginjaar, Persons }) => {
                // Include persons with starting year equal to the current year
                const personsFromCurrentYear = Persons.filter((person) => {
                    return parseInt(person['Beginjaar'], 10) === Beginjaar;
                });
```
Here we first make a empty array named `accumulatedPersons` which will later hold all the people that are currently still active in the parliament each year. We start to iterate over `sortedResultBeginjaar` which will take a object as parameter that has the properties `Beginjaar` and `Persons`. `Beginjaar` is always a string and `Persons` is an array that holds objects of the members of the parliaments that started that year. We use `.filter()` to make sure that the `Beginjaar` of each person is the same as `Beginjaar` and turn it into a number. This returns an array with objects all the members with the same `Beginjaar`. We save this array with objects to the variable `personsFromCurrentYear`.

We add the `personsFromCurrentYear` to the array `accumulatedPersons`. 
```javascript
// Add persons from the current year
                accumulatedPersons = accumulatedPersons.concat(
                    personsFromCurrentYear
                );
```

We return an object with the property `Beginjaar` and `Persons`

```javascript
return {
                    Beginjaar,
                    Persons: accumulatedPersons.slice(), // Copy the accumulatedPersons array to avoid reference issues
                }
```
To the `Persons` property we give it the value of `accumulatedPersons`. We have saved this object to `finalResult`.

When we iterate over the entire `sortedResultBeginjaar` again, we get a new `Beginjaar`. `accumulatedPersons` holds all the people of the previous year. We compare the new `Beginjaar` to last years members `Eindjaar` in `accumulatedPersons` and check all the members who's end year isn't met and reassign this to `accumulatedPersons`. When the `Beginjaar` is the same as `Eindjaar` then that means this member does not work anymore in this year and should not be included anymore in `accumulatedPersons`.

```javascript
// Include persons from previous years if their ending year is equal to or later than the current year
                accumulatedPersons = accumulatedPersons.filter((person) => {
                    return parseInt(person['Eindjaar'], 10) >= Beginjaar;
                });
```




















## Further transformation and start of d3.js treemap (wednesday 10-01-2024)

```javascript
        // Group by Beginjaar and Beginmaand
        const groupedData = d3.group(
            data,
            (d) => Math.floor((parseInt(d['Beginjaar'], 10) - 1815) / 16), // Group every 16 years starting from 1815
            (d) => d['Beginjaar'],
            (d) => d['Beginmaand']
        );
```

We add another group ```Beginmaand```. We do this to make the groupings a bit more detailed so that you are able to see persons in the parliament in each month instead of each year. We also made sure the years are first grouped in increments of 16 years. This purely done from a UX standpoint, because it would be overwhelming to see 205 squares representing a year all at once.

### Treemap
After we have transformed all the data and saved it in `finalResult`. We can now use this data to create a treemap. 
A treemap in d3 uses a couple of things.
* **Create a hierarchy**

In order to create a hierarchy we must use the `.hierarchy()` method. This method takes in an object. To create a hierarchy we nest objects and must give them the property name `children`

* **Choose a layout**

Hierarchy can be used with different types of layout like treemap, sunburst, packed circles etc. We have to use the right method for the layout we want to create. (in this case a treemap)



To start creating a treemap we first set the dimensions of the treemap.

```javascript
        const widthTreemap = 2000;
        const heightTreemap = 1000;
```

We then call `d3.hierarchy()` to create a hierarchy of our data and save it to variable `root`

```javascript
const root = d3.hierarchy(finalResult);
        root.sum((d) => d.value);
```
Here we later call `.sum()` to sum up the property that needs to be counted in order to create the right size of the rectangles in our treemap. In this case we use sum to the `d.value` in our data. Each person in our dataset has the value of 1. Now d3 can use this to calculate the percentage of the whole for each square in our treemap.

Now we choose a layout. Since we make a treemap we use the `.treemap()` layout and set the size of the treemap. After that we call layout and pass in our hierarchy as an argument.

```javascript
        const layout = d3.treemap().size([widthTreemap, heightTreemap]);

        layout(root);
```
Here we use `d3.treemap()` to create a treemap layout and set the size with `.size()` that takes in an array that sets the width and height of the treemap. In this case we saved the width and the height in the variables `widthTreemap` and `heightTreemap` and pass this in as arguments. We save this to the variable `layout`.
We then call `layout` and pass in our hierarchy saved in variable `root` as argument.

#### Create visualisation
Now to create our treemap, we want to create a treemap that is interactive. Meaning we want a treemap where you can click on each rectangle and zoom in on the rectangle that is clicked and see a new treemap coming out of it.

To create the actual visualisation we first create the x and y scales.
```javascript
        const xScale = d3.scaleLinear().range([0, widthTreemap]);

        const yScale = d3.scaleLinear().range([0, heightTreemap]);
```
We save each scale to a variable `xScale` and `yScale` and set the `.range()` to the width and the height of the treemap. (we do not set the `.domain() yet)

We now create a function where our visualisation is going to happen. We call this function `createTreemap`. It accepts one parameter called `data` which is the data of our treemap.

```javascript
const createTreemap = (data) => {
            const visualisation = d3
                .select("svg")
                .selectAll("g")
                .data(data)
                .join("g");
...
}
```
Within this function we `.select()` our svg element and `.selectAll()` the g element. We then load our `data` parameter in `.data()` and use `.join` to create all the g elements. We save this in a variable called `visualisation`.

Next we create our treemap by adding rectangles and giving each rectangle the right dimensions.

```javascript
        const createTreemap = (data) => {
...
            // Create rectangles
            visualisation
                .append("rect")
                .attr("fill", "transparent")
                .attr("stroke", "black")
                .attr("x", function (d) {
                    return xScale(d.x0);
                })
                .attr("y", function (d) {
                    return yScale(d.y0);
                })
                .attr("width", function (d) {
                    return xScale(d.x1) - xScale(d.x0);
                })
                .attr("height", function (d) {
                    return yScale(d.y1) - yScale(d.y0);
                })
                
...
```
In this code we `.append()` `rect` element to each created `g` element. We add some styling to the rectangles and change position of each `rect` with `.attr()` `x` and `y`. 

The hierarchy saved in variable `root` contains the following properties of each element: 
* `x0` : x position measured from **left** side of rectangle. 

* `x1` : x position measured from **right** side of rectangle. 

* `y0` : y position measured from **top** side of rectangle. 

* `y1` : y position measured from **bottom** side of rectangle.

We can use this to set the following attributes: the `x` to `d.x0`, `y` to `d.y0`, `width` to `d.x1 - d.x0` and `height` to `d.y1 - d.y0`

When the user clicks on a rectangle, we want the new treemap to take the full size of the screen like the previous treemap. To do this we use the `xScale` and `yScale` for all the attribute `x`, `y`, `width` and `height` (like you can see in the code above).

### Make it clickable
Lastly to make it clickable we added a `.on( 'click', {...})`
```javascript
        const createTreemap = (data) => {
...
                .on("click", (e, d) => {
                    d3.selectAll("g").remove();
                    xScale.domain([d.x0, d.x1]);
                    yScale.domain([d.y0, d.y1]);
                    createTreemap(d.children);
                });
...
```

when the user clicks on a rectangle in the treemap, the following happens: 
* All the `g` elements will be removed
* xScale and yScale get a `.domain()` which is set to the dimensions of the clicked element. (in other words, it's set to the parent of the children)
* the function `createTreemap(d.children)` is called and takes as argument the children of the clicked element. A new treemap will be created based on the children of the clicked element/rectangle.


### Creating labels
Next we create labels for each rectangle in the treemap.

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
here we `.append()` text element to each `g` element. We then create `.text()` and get the value of each first element in the object, by first turning the object `d.data` into an array with the values of the object and get the first element in the array. We then set the position with the `x` and `y`.

Lastly when the page loads we want to immidiatly show our first treemap.

```javascript
        const onPageLoad = () => {
            xScale.domain([0, widthTreemap]);
            yScale.domain([0, heightTreemap]);
            createTreemap(root.children);
        };

        onPageLoad();
```
Here we create a function called `onPageLoad()`. This function sets the `.domain()` of `xScale` and `yScale` to the height and width of the treemap. It then calls the `createTreemap()` function with argument `root.children`.





