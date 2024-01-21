To show some of the layers underneath the treemap we have created a function. This function handles the clicks and the new data that must be shown for the new treemap. This function gets called AFTER someaone has clicked on a rectangle in the treemap

```javascript
        // get new data when new treemap is about to be created
        const updateTreemap = (d) => {
            // change scale based on new dimensions
            xScale.domain([d.x0, d.x1]);
            yScale.domain([d.y0, d.y1]);
            let newData;
            // update new data
            // if at top layer (root / 0) only show children. Else also get descendants.
            if (d.depth === 0) {
                newData = d.children;
            } else {
                newData = d3.reverse(d.descendants());
                newData.pop();
            }
            // update top layer of treemap that can be clicked on
            topLayer = d3.min(newData, (item) => item.depth);
            // create treemap with new data
            createTreemap(newData);
        };
```
* We create a function called `updateTreemap` that has a parameter of `d` which will hold the data of the clicked rectangle 
* We set a new scale `.domain()` based on the clicked rectangle 
* We create an empty variable called `newData`
* When we are at the first treemap (the range of years) we do not show the layers underneath. We do this because loading all the data to the page at this stage will slow down the page a lot. And it's a lot of rectangles.
* the `d.depth ==== 0` stands for the first treemap with range of years. We only show the `d.children` with this treemap. 
* Everything else gets the `d.descendants()`. Which shows everything.
* A variable called `topLayer` gets reassigned the minimum available depth in the `newData`. This shows what the top layer of the treemap is
* Then the `createTreemap()` gets called with the `newData`
