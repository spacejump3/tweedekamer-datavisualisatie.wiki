# Week 2

## Breadcrumbs
To navigate the page we decided to use breadcrumbs. This way the user can see where on the page he is and can easily go one or more treemaps back. 

First we create an empty array that will hold and remember all the clicked treemaps. 

```javascript
        let breadcrumbsArr = [];
```
Then when the user clicks on the treemap, this array needs to be filled with information

When user clicks on the treemap a new function in `createTreemap` will be called named `updateBreadcrumbs(d)`
```javascript
const createTreemap = (data) => {
...
d3.selectAll("g").on("click", (e, d) => {
                ...
                    // new function call
                    updateBreadcrumbs(d);
                ...
            });
        };

```

### updateBreadcrumbs
```javascript
const updateBreadcrumbs = (d) => {
            // get name of the new breadcrumb
            const breadcrumName = getLabels(d);
            // push object to array containing name of breadcrumb and Node / data
            breadcrumbsArr.push({ name: breadcrumName, node: d });
            // create new breadcrumb on page with updated array
            createBreadcrumbs(breadcrumbsArr);
        };
```

* Here we call the function `getLabels(d)` and save it to variable breadcrumbs. This gets the name of our breadcrumb
* Then we push to the `breadcrumbsArr` an object with properties `name`(holding name of the label) and `node`(data).
* We then call a new function `createBreadcrumbs(breadcrumbsArr)`

### createBreadcrumbs
This function handles the creation of the breadcrumb on the page with D3.

```javascript
const createBreadcrumbs = (breadcrumbArr) => {
            // make breadcrumbs appear on page
            d3.select("#breadcrumps")
                .selectAll("li")
                .data(breadcrumbArr)
                .join(
                    (enter) => {
                        const select = enter.append("li");
                        select.append("a");
                        select.append("span");
                    },
                    (update) => update,
                    (exit) => exit.remove(),
                );


d3.selectAll("ul a")
                .attr("href", "#")
                .text((d) => d["name"])
                .on("click", (e, d) => {
                    // update treemap after clicking on a breadcrumb
                    updateTreemap(d["node"]);
                    removeBreadcrumbs(d);
                });

            d3.selectAll("span").text(" >");
        };
```
* Here we have use d3 to select all `li` elements on the page. 
* In the `data()` we use the `breadcrumbArr`. 
* In the `join()` when new elements enter, we `.append()` the following elements `li`, `a`, `span`. 

* We then `.select()` all the `ul a` elements
* We make add the text saved in our object called `name` that hold the name of the clicked element
* Whenever a user clicks on a breadcrumb the `updateTreemap(d["node"])` gets called. This created a new treemap by taking the property `node` which holds the data of that particular treemap.
* Then another new function for the breadcrumb called `removeBredcrumb()` gets called. Which takes as argument the `d` which hold the data of the clicked breadcrumb.

### removeBreadcrumb
When the user clicks on a breadcrumb, the breadcrumb needs to remove the excess elements in the breadcrumbs by removing elements in the `breadcrumbsArr`

```javascript
const removeBreadcrumbs = (d) => {
            // remove excess breadcrumbs in array
            const findIndex = breadcrumbsArr.indexOf(d);
            breadcrumbsArr.splice(findIndex + 1);
            // create new breadcrumb on page with updated array
            createBreadcrumbs(breadcrumbsArr);
        };
```
* First we find the index of the clicked breadcrumb and save it to variable `findIndex`
* We use this index to `.splice()` the `breadcrumbsArr` to where this index is at + 1
* Then we call `createBreadcrumbs(breadcrumbsArr)` to create new breadcrumbs on the page


## Sources
* [Medium.com - How to Convert a Month Number to a Month Name in JavaScript](https://javascript.plainenglish.io/javascript-convert-month-number-to-name-7f1466c4d6f7#:~:text=To%20convert%20a%20month%20number%20to%20a%20month%20name%2C%20create,a%20specified%20locale%20and%20options.&text=Our%20getMonthName()%20function%20takes,the%20month%20with%20that%20position.)