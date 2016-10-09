# sasutils code snippets

## Listing expanders

The following example will list all SAS expanders found in sysfs.

```python
from sasutils.sas import SASExpander                                                            
from sasutils.sysfs import sysfs                                                                

# sysfs is a helper to walk through sysfs (/sys)
for node in sysfs.node('class').node('sas_expander'):

    # Instantiate SASExpander with the sas_expander sysfs
    # device class
    expander = SASExpander(node.node('device'))
                                           
    # To get its sysfs name, use:
    print(expander.name)
    # To access its attributes, use:
    print('  %s' % expander.attrs.product_id)
    # To get attributes from the sas_device sysfs class, use:
    print('  %s' % expander.sas_device.attrs.sas_address)
```

Result:
```
expander-21:0
  Switch184
  0x50012be001234bff
expander-21:1
  JB4602 SIM 0
  0x5001636001234d7f
expander-22:0
  Switch184
  0x50012be001234c7f
expander-22:1
  JB4602 SIM 1
  0x5001636001234e3f
```