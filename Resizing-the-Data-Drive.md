We recently had to resize the data drive that was being used by the Colouring Britain server, as we had used up all of the available space. This process involves multiple steps, including resizing the drive via the Azure Portal and then updating the settings on the Virtual Machine (VM) to account for the changes.

## Azure
On the Azure Portal, open the `cl-production` VM and go to 'Settings' -> 'Disks', and under 'Data Disks' select `
cl-production_DataDisk_0`. Go to 'Settings' -> 'Size + Performance'. You can then select the new size of the disk (we recently upgraded it from 256GB to 512GB).

![image](https://github.com/user-attachments/assets/19462919-1abf-4aa7-9a0b-07bfdb72e086)

Once you have selected the new size, click 'Save' and it should apply the changes. The machine now has a larger disk.

_Note: You may have to reboot/restart the virtual machine for the settings to take effect. _

## On the VM
The disk has now been resized, but the Operating System (OS) on the VM may still register the disk at the old size. To fix this may require two steps, first resizing the partition on the drive, and then expanding the file system to the same size as the partition.

### Grow the Partition

Use the fdisk command `sudo fdisk /dev/sda` to edit the size of the partition. The easiest way appears to be to to use the `d` command to delete the partition (a prompt will ask you which one you want to delete) and then use 'n' to create a new one (a prompt will ask for the size values).

![image](https://github.com/user-attachments/assets/097593e8-0488-4db5-8061-038243ff18ac)

_Note: You may have to unmount (`sudo umount /dev/sda1`) and then mount (`sudo mount /dev/sda1 /datadrive`) the drive to make these changes._

### Grow the File System

The drive is XFS format and so the command you need to run is `sudo xfs_growfs /dev/sda1`. That will expand the file system to fill the available space on the partition.

## Acknowledgements
Not all of these steps may be necessary, but they were the steps that Mike followed to resize the drive. Thanks to [John Snowdon](https://rse.ncldata.dev/team/john-snowdon) of the [Newcastle RSE Team](https://rse.ncldata.dev/) for his help in diagnosing and fixing the problem.