Forge Role Structure Documentation
=================
Some description

Requirements
------------
#### Manufacturer
- `Dell`
- `HP`
- `Lenovo`
- `Quanta`
- `SuperMicro`

Attributes
----------

#### [:forge]
This is some text describing the Global Forge section.
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:bypass_hardware_validation]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Ignore hardware misses and continue validation?</td>
  <td><tt>false</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][:bios]
This is some text describing the BIOS section.
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:firmware][:update]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Update with the file specified in <tt>[:update_file]</tt>.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_file]</tt></td>
  <td><tt>String</tt></td>
  <td>Firmware update file (Excluding full path).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_version]</tt></td>
  <td><tt>String</tt></td>
  <td>Version of the firmware file (Used for validation).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_forced]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Run the update package regardless of current version.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:validate]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Whether to validate the firmware version or not.</td>
  <td><tt>true</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][:bmc]
This is some text describing the BMC section.
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:firmware][:update]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Update with the file specified in <tt>[:update_file]</tt>.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_file]</tt></td>
  <td><tt>String</tt></td>
  <td>Firmware update file (Excluding full path).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_version]</tt></td>
  <td><tt>String</tt></td>
  <td>Version of the firmware file (Used for validation).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_forced]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Run the update package regardless of current version.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:validate]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Whether to validate the firmware version or not.</td>
  <td><tt>true</tt></td>
</tr>
<tr>
  <td><tt>[:license][:validate]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Whether to validate the BMC license against <tt>[:license][:license_type]</tt> or not.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:license][:license_type]</tt></td>
  <td><tt>String</tt></td>
  <td>License string. e.g. "iDRAC8 Enterprise License"</td>
  <td><tt>true</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][:raid]
This is some text describing the RAID section.
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:configure]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Configure RAID with the file specified in <tt>[:config_file]</tt>.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:config_file]</tt></td>
  <td><tt>String</tt></td>
  <td>RAID configuration file (Excluding full path).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:config_params][:jbod_mode]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:config_params][:exceptions]</tt></td>
  <td><tt>Array</tt></td>
  <td></td>
  <td><tt>[]</tt></td>
</tr>
<tr>
  <td><tt>[:config_params][:vdnames]</tt></td>
  <td><tt>Array</tt></td>
  <td></td>
  <td><tt>[]</tt></td>
</tr>
<tr>
  <td><tt>[:config_params][:fastinit]</tt></td>
  <td><tt>Array</tt></td>
  <td></td>
  <td><tt>[]</tt></td>
</tr>
<tr>
  <td><tt>[:validate]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>true</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][:peripherals][\<PERIPHERAL ID\>]
This is some text describing the Peripherals section.
##### Supported Peripherals
- `FusionIO` - `[:fusionio]` - FusionIO has only been tested to run on Dell Poweredge systems.

Some more text
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:firmware][:update]</tt></td>
    <td><tt>Boolean</tt></td>
  <td>Update with the file specified in <tt>[:update_file]</tt>.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_file]</tt></td>
  <td><tt>String</tt></td>
  <td>Firmware update file (Excluding full path).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_version]</tt></td>
  <td><tt>String</tt></td>
  <td>Version of the firmware file (Used for validation).</td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:update_forced]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Run the update package regardless of current version.</td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:firmware][:validate]</tt></td>
  <td><tt>Boolean</tt></td>
  <td>Whether to validate the firmware version or not.</td>
  <td><tt>true</tt></td>
</tr>
<tr>
  <td><tt>[:driver][:driver_version]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:driver][:driver_kernel]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>""</tt></td>
</tr>
<tr>
  <td><tt>[:settings][:configure]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:settings][:config_file]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>""</tt></td>
</tr>
</tbody>
</table>

#### [:forge][:peripherals][:fusionio]
Some cool description
##### Requirements
- `Dell` - FusionIO is only supported on Dell systems at the moment.

<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:settings][:config_params]</tt></td>
  <td><tt>N/A</tt></td>
  <td>NOT IMPLIMENTED</td>
  <td><tt>N/A</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][burn_in][:hdd]
Some more really cool text goes here!
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:hdd][:enabled]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:duration]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>120</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:allow_ssd]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:block_size]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>4k,2k</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:continue_on_error]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>none</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:direct]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>0</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:fallocate]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>posix</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:file_size]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>1G</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:io_depth]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>10</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:io_depth_batch]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>4</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:io_engine]</tt></td>
  <td><tt>String</tt></td>
  <td></td>
  <td><tt>libaio</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:no_random_map]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>true</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:num_jobs]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>6</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:size_percent]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>10</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:thread]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>true</tt></td>
</tr>
<tr>
  <td><tt>[:hdd][:fio_params][:verify_fatal]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>1</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][burn_in][:cpu]
Some more really cool text goes here!
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:cpu][:enabled]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:cpu][:duration]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>120</tt></td>
</tr>
<tr>
  <td><tt>[:cpu][:mem_usage_percent]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>100</tt></td>
</tr>
</tbody>
</table>

---
#### [:forge][burn_in][:mem]
Some more really cool text goes here!
<table>
<tbody>
<tr><th>Key</th><th>Type</th><th>Description</th><th>Default</th></tr>
<tr>
  <td><tt>[:memory][:enabled]</tt></td>
  <td><tt>Boolean</tt></td>
  <td></td>
  <td><tt>false</tt></td>
</tr>
<tr>
  <td><tt>[:memory][:duration]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>120</tt></td>
</tr>
<tr>
  <td><tt>[:memory][:mem_usage_percent]</tt></td>
  <td><tt>Integer</tt></td>
  <td></td>
  <td><tt>100</tt></td>
</tr>
</tbody>
</table>