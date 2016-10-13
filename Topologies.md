
## Experimental SAS topologies

Single host, dual SAS HBA, dual SAS switch (sassw1 and sassw2) connected to single JBOD SIM (jbod1-1). It is not a tree topology anymore, not sure it is really supported. `sas_discover` output:

```
server1
|--host29 
|  `---8x--expander-29:0  
|          |---1x--end_device-29:0:0 enclosure sassw1 
|          `---4x--expander-29:1  
|                  |---1x--end_device-29:1:60 enclosure jbod1-1 
|                  |---4x--expander-29:2  
|                  |       `---1x--end_device-29:2:0 enclosure sassw2 
|                  `-- 60 block devices (use -vv for details)
`--host30 
   `---8x--expander-30:0  
           |---1x--end_device-30:0:0 enclosure sassw2 
           `---4x--expander-30:1  
                   |---1x--end_device-30:1:60 enclosure jbod1-1 
                   |---4x--expander-30:2  
                   |       `---1x--end_device-30:2:0 enclosure sassw1 
                   `-- 60 block devices (use -vv for details)
```