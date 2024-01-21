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
