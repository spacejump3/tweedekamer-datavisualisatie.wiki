For each filter we have used colours. We created a legenda to get a better idea what each color for each filter means instead of having to continuously hover over it. The legenda works dynamic, meaning it looks what filter is applied and what colours are used in the current treemap to create a legenda. On each change the legenda changes as well. 

First we create the html
```javascript
<section id="legenda">
    <h2>Legenda</h2>
</section>
```
* It has the id of `legenda`


To make it dynamic the legenda has to change whenever the user clicks to change a filter and when the treemap gets updated with a new dataset. So we must call a function in the `updateTreemap()` and in the `.on('change')` of the radio buttons filter. 

```javascript
const updateTreemap = (d) => {
...
            createLegenda(newData);
}

        d3.selectAll("[name=filter]").on("change", () => {
...
            createLegenda(newData);
}
```
* We call the function `createLegenda()` in both the `updateTreemap()` and `.on('change')`

### createLegenda()
This function creates a legenda and takes a parameter called `data`. Based on what data is shown in the treemap it will be given to the function as an argument. Then the function creates a legenda out of it. 

```javascript
        const createLegenda = (data) => {
            const filterType = checkFilter();
            data = data.filter((item) => item.depth === 4);
            const groupFracties = d3.group(data, (d) => d.data[filterType]);

            d3.select("section")
                .style("display", "flex")
                .style("flex-direction", "column");

            const legenda = d3
                .select("#legenda")
                .selectAll("#legenda > div")
                .data(groupFracties)
                .join((enter) => {
                    const group = enter.append("div");
                    group.append("div");
                    group.append("p");
                });

            d3.select("#legenda")
                .selectAll("#legenda > div")
                .style("display", "flex")
                .style("align-items", "center")
                .style("order", (d) => (d[0] === "overige" ? "3" : ""));

            d3.select("#legenda")
                .selectAll("#legenda > div")
                .select("p")
                .text((d) => d[0])
                .style("margin", "0")
                .style("margin-left", "0.5rem");
            // .attr('x', 60)

            d3.select("#legenda")
                .selectAll("#legenda > div")
                .select("div")
                .style("width", "2rem")
                .style("height", "2rem")
           
```
* The `createLegenda()` takes in a parameter called `data` which will hold the data of the treemap being shown.
* The function `checkFilter()` gets called and the output is saved to the variable called `filterType`
* `data` gets reassigned by using `.filter()` so it will only hold the data of the members (depth = 4)
* We create a group with unique values by calling on the `filterType` in the data

* We add styling to the `section` element
* We create new `div` elements and bind the `groupFracties` to the `.data()`
* We create a `div` and within that `div` we create another `div` and a `p` element

* We then add more styling to the child `div` element
* To the `p` element we say we want the `d[0]` to get the name of each legenda item
* To the `div` within the `div` we add a `fill` color by using the `colorScale()` and calling name

A problem that we faced while making the legenda is that there are more than 40+ fracties around 2010-2023 so our legenda became very long and it had to use (too) many colors that ended up sometimes looking too much like each other. We solved this problem by putting little 'eenmansfracties' in to a categorie called 'overige'. This lowered down the amount of facties a bit. 

Geslacht:

<img width="165" alt="Screenshot 2024-01-23 at 22 29 04" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/53571a25-bd46-4362-9045-a24e9d53af14">


Fracties:

<img width="269" alt="Screenshot 2024-01-23 at 22 29 47" src="https://github.com/spacejump3/tweedekamer-datavisualisatie/assets/112821013/32b6ee8b-0670-412c-ad06-c59518a59fe0">









