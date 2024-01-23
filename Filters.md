This week we have added 2 filter options. We have done this to make it more interesting to see what types of people entered and left the parliament. We have chosen the filters on fractie and gender. This is how we implemented it

first we add 2 filters in the html that the user can click on, so that we can write a function that can handle the filter applying to the visualisation. 

```javascript
<input type="radio" name="filter" id="geslachtFilter" value="fractie" checked><label for="geslachtFilter">Geslacht</label>
<input type="radio" name="filter" id="fractieFilter" value="fractie"><label for="fractieFilter">Fractie</label>
```
* We use 2 radio buttons with both an id of `geslachtFilter` and `fractieFilter`. Each will handle it's own filter type.

We now have to find a way that when a user clicks on 1 of these button, something needs to happen. 

```javascript
d3.selectAll("[name=filter]").on("change", () => {
            // turn on filter
            const filterType = checkFilter();
            filterFunction(filterType);
        });
```
* We use a `.on('change')` to listen to any changes in the radio buttons.
* We then call the `checkFilter()` function. This will return a string of the type of filter that is being clicked on. It will be saved to the variable `filterType`
* We then call the `filterFunction()` function which will take `filterType` as an argument. This function will handle the filtering and visualising it

### `checkFilter()`
to find out which of these buttons is clicked, we have created the `checkFilter()` function. It will return a string. 

```javascript
const checkFilter = () => {
            if (d3.select("#fractieFilter").property("checked")) {
                return "fractieFilter";
            } else {
                return "Geslacht";
            }
        };
```
* We create a function called `checkFilter()`
* It then checks if the radio buttons of the fractie which has the id of `#fractieFilter`, contains the property checked. This returns either true or false.
* If the fractie is checked it returns the string `fractieFilter`
* if the fractie is not checked it means the gender is checked so it returns the string `Geslacht`.

### `filterFunction(filterType)`
To make the right filter work, we create this function to create and visualize it on screen. 

```javascript
        const filterFunction = (filterType) => {
            const valuesFilter = d3.group(data, (d) => d[filterType]);

            let extendedColors = [...d3.schemePaired, ...d3.schemeTableau10];

            colorScale = d3
                .scaleOrdinal()
                .domain(valuesFilter)
                .range(extendedColors);

            d3.selectAll("#treemap rect").attr("fill", (d) => {
                if (d.depth === 4) {
                    return colorScale(d.data[filterType]);
                } else if (d.depth === 1) {
                    return "red";
                } else {
                    return "transparent";
                }
            });
        };
```
* We create the `filterFunction()` function which takes in a parameter called `filterType`. This will be a string of the type of filter that the user has clicked on. 
* We create a group with `d3.group()` which will return all the unique values that the `d[filterType]` will generate. 
* then we create a color scheme using d3 built-in color schemes. We use 2 of them because 1 doesn't have as many colors in them for our filters. 

* Now we create a color scale for our function. We want each unique value to have it's own color. We use `valuesFilter` in our `.domain()`. Domain takes in all the available unique values and assign to it the colors given in `.range()`
* In the range we give it our colorscheme called `extendedColors`

Next we visualize this created color scheme in our treemap.
* We select all the `rect` elements in our treemap and and change the attribute `fill`
* We get the `d` value of each rect and look which of the rect has a depth of 4 (rectangles of the members)
* To all the members we apply our `colorScale()` to the `d.data[filterType]`. So that the right color is given to the rectangles. 
* If the depth is 1 (rectangles of the range of years) the fill should be `red`
* If it has any other depth it should return `transparent`

The filter must still be on after the user clicks on the treemap and a new treemap is being created. To do this we also called these functions in the `updateTreemap()` 

```javascript
        const updateTreemap = (d) => {
...
            const filterType = checkFilter();
            filterFunction(filterType);
```

A problem that we faced is that we noticed that sometimes when you click on a rectangle and a new treemap is being created the colors of the treemap of that same value changes too. This could be a little confusing to the user and might feel like you suddenly look at a different fractie. We haven't figured out why this happens and how to stop it from happening. Unfortunately we didn't have enough time to figure it out so we accepted it for what it is and would have looked into in if we had more time. 

### What it looks like so far
Geslacht filter:

<img width="500" alt="Screenshot 2024-01-23 at 21 48 35" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/dca2dd70-5dae-46b5-adfb-6c128bbb6da0">


Fractie filter:

<img width="500" alt="Screenshot 2024-01-23 at 21 48 18" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/e62b8f28-e868-4d14-8c9e-47a731475114">


