# Background
I favor to regulate some sensor values in `qemu` (e.g, an emc1413 device) to set off an event, and the usage of `qom` does this perfectly.
Maybe you can say, you can use set threshold, or in sensor process to create a fake value to do that,I suppose this may additionally have some unknown effects, and I assume it would be extra simple to simulate immediately from the hardware. This is lucky that `qom` has functionality to do that.

# BTW
What is qemu command.
`qemu` has a built-in interactive command line, you can type `ctrl+a` as the prefix key, and type `c` to entry the command line.

# How to do it

In qemu, we can use the `qom` commands set, named `qom-list`, `qom-set`, `qom-get`.
## list
All devices are the objects in qemu, for example. I have a `emc1413` in `i2c3`, you can
use the command `qom-list aspeed.i2c.bus.3` to list all devices that under bus3
```
(qemu) qom-list aspeed.i2c.bus.3
# result 
type (string)
realized (bool)
child[0] (link<emc1413>)
hotplug-handler (link<hotplug-handler>)

# then I want to get more details about the child[0]
# you just need append a `/child[0]` in command and try again
(qemu) qom-list aspeed.i2c.bus.3/child[0]
type (string)
parent_bus (link<bus>)
realized (bool)
hotplugged (bool)
hotpluggable (bool)
address (uint8)
temperature1 (int)
temperature2 (int)
temperature0 (int)
temperature3 (int)
```
## get
as above, the `temperature1`, `temperature2` ... are the properties of the device `aspeed.i2c.bus.3/child[0]`.
Here I want get the `temperature0`, you simply need use command `qom-get aspeed.i2c.bus.4/child[0] temperature0`
```
(qemu)  qom-get aspeed.i2c.bus.3/child[0] temperature0
34000

```

## set 
same as get.
```
(qemu) qom-set aspeed.i2c.bus.3/child[0] temperature0 35000

# now, I check the value in sysfs(not qemu command), As you can see, the value has changed to the one just set
cat /sys/class/i2c-dev/i2c-3/device/3-004c/hwmon/hwmon2/temp1_input
35000

```

# End
I'm a new comer, perhaps you are already recognised and you have some superior usage,
Please add some feedback let me to learn, thanks.



