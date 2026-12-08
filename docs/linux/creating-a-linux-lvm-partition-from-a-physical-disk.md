# Creating A Linux LVM Partition From A Physical Disk

To format a disk using `fdisk` in Ubuntu, follow these steps:

1. **Open a terminal and run `fdisk`**:
   Replace `/dev/sdX` with your actual disk identifier.
   ```sh
   sudo fdisk /dev/sdX
   ```

2. **Create a new partition table**:
   - Type `o` and press Enter to create a new empty DOS partition table.

3. **Create a new partition**:
   - Type `n` and press Enter to create a new partition.
   - Choose `p` for primary partition.
   - Enter the partition number (usually `1`).
   - Press Enter to accept the default first sector.
   - Press Enter to accept the default last sector (use the entire disk).

4. **Change the partition type (optional)**:
   - Type `t` and press Enter to change the partition type.
   - Enter the hex code for the desired type (e.g., `8e` for Linux LVM).

5. **Write the changes**:
   - Type `w` and press Enter to write the changes to the disk and exit `fdisk`.
