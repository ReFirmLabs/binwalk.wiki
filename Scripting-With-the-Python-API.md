### The Binwalk API Described in 12 Lines of Code

```python
import binwalk

# Equivalent to: '$ binwalk --signature firmware1.bin firmware2.bin'
bw = binwalk.Modules('firmware1.bin',
                     'firmware2.bin',
                     signature=True)

# Execute the scan and loop through the results from each executed module
for module in bw.execute():

    print ("%s Results:" % module.name)

    for result in module.results:
        print ("\t%s    0x%.8X    %s" % (result.file.name, 
                                         result.offset, 
                                         result.description))
```

This should be enough to get most people started; read the [API documentation](https://github.com/devttys0/binwalk/blob/master/API.md) for more details.