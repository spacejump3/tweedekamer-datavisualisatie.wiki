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