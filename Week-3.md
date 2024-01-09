# Week 3

## Data transformatie
We hebben de 

``` javascript
        const data = await d3.json('TweedeKamer_perioden.json');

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