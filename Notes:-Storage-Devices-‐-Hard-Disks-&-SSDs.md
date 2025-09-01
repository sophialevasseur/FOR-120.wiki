### Storage media 
* In general, mass storage tech are grouped into three broad categories
* > Magnetic media
* > > Hard disks and tapes
* > Non-volatile memory (flash
* > Optical media

# HDD - Various Form Factors
* 3,5”
* 2.5”
* 1.8”

## Consumer HDD Types
* Pata is older
* > Has pin-connecter
* SATA is newer
* > Has card-edge-connecter
* > Left card connects mother board
* > Right side connects power

## Still around
* ‘SCSI’ – Small Computer System Interface
* > Aka Scuzzy
* > Uses molex power

## PATA/IDE Interface
* 40-position connector; 39-pin interface
* IDE drive jumper options
* > Master
* > Slave
* > Cable select
* > Note original jumper setting prior to imaging
* Standard power connector
* ‘IDE’ – Integrated Drive Electronics
* > Aka PATA
* pATA and Scuzzy are old

## Current Technology
* ‘SATA’ – Serial Advanced Technology Attachment
* ‘SAS’ – Serial Attached SCSI
* > The interfaces look the same! (the only difference is the separator)

<img width="514" height="337" alt="{646EE7BB-F143-4518-941E-7DAF064D6BD2}" src="https://github.com/user-attachments/assets/2e563629-cd1f-4e05-9a5c-6236c1f197a0" />

## Where does Data reside
* Disk Platter – round flat, magnetic or ceramic discs in a hard drive that holds the actual data
* > Made of two materials
* > > Substrate Material 
* > > Magnetic Media Coating
* > Disk Platter Organization
* > > Each platter has two sides
* > > A hard drive can have multiple platters

<img width="457" height="216" alt="{F7DCF807-79A1-4230-BB94-E1AB0504FCE3}" src="https://github.com/user-attachments/assets/eaf4b315-055f-4c54-8f0c-3bc8a8514086" />

## Track
* Concentric circles where all the information is stored.
* > Modern disks contain 10k+ tracks
* > Each platter within a hard drive will have the same amount of tracks

<img width="447" height="232" alt="{D5903CEE-4F6B-44A1-A837-C32179EE111A}" src="https://github.com/user-attachments/assets/b67e1000-245d-4fae-9396-a1080fdbedb0" />

## Tracks and Sectors
<img width="484" height="422" alt="{AB411E37-A886-4241-888C-7A6A3D0AEDCA}" src="https://github.com/user-attachments/assets/659bd644-b80d-4df2-9ddd-969914746bf1" />

### Definition
* Cylinder
* > A group of tracks in a hard drive that can be accessed at the same time by the read/write head
* > Typically we refer to cylinder and not the track number

<img width="427" height="332" alt="{6EE16644-6D26-4F6F-8189-0689F7A92DD1}" src="https://github.com/user-attachments/assets/5d2f4215-449f-4eb3-810d-5872643cf452" />

## Disk Drive terminology (4) 
* Putting it all together
* > Number of cylinders (tracks), heads (sides), and sectors (aka CHS) uniquely identify the physical geometry of the storage units on a disk  
* > CHS also yields disk capacity:
* > > Capacity = Cylinders x Heads x Sectors x sector_size
* Logical Block Addresses (LBA)

## Calculating Disk Capacity
* Western Digital 26400
* > 13328 cylinders
* > 15 heads
* > 63 sectors/track
* > 512 B/sector
* > Capacity = 13328 x 15 x 63 x 512 = 6,448,619,520 B

## Where does that Data reside
* Why more than 1 platter
* > Add more storage
* > As more platters are added to the fixed HHD, the gaps between each disk decreases
* > > More susceptible to vibrations and platter imperfections
* The TREND has been to decrease the number of platters by increasing the area density on each

## Sectors
* The physical unit of hard drive data storage
* > A “bucket” to store parts of a file into
* > Typically 512 bytes in size + some additional bytes for internal drive control
* > 1 sector = 4096 (4K) bytes for new disks
* > Assume 512 unless there is something on manufacturing label that suggests otherwise

<img width="765" height="288" alt="image" src="https://github.com/user-attachments/assets/c90fce78-a5e0-4ee8-a2e9-da943bcf56ca" />

* + info?
* > ID Information
* > > Sector # and status (good/bad)
* > > If bad you don’t wanna store data there
* > Synchronization fields
* > > Helps drive controller guide the read process
* > ECC 
* > > Error correcting code the ensures data integrity
* > > Theres a certain level of failure we expect for sectors which is why we move away from hard drives
* Bad Sectors
* > Areas of the platter that are damaged and not useable
* > > Caused by
* > > > Excessive read/writes
* > > > Certain viruses
* > > > Sudden voltage surges
* > The process of identifying Bad Sectors – defect mapping
* Modern hard drives will have a pool of reserved sectors to pull from when one fails
* > This process is called Spare Sectoring
* When Bad Sectors are identified, they can not easily be seen by any operating system
* > Typically hardware devices such as the PC-3000 is required. 

## REVIEW
* > Physical storage container for data
* > Lives on Tracks
* > Typically 512 Bytes or 4KB (direct user action required to change)
* > Metadata (info) stored in each Sector that helps hard drive functionality
* > Sectors can fail

## File Fragmentation on HHD


<img width="553" height="312" alt="{4BA4DFB2-A25A-4CEB-995C-5A494D9A7741}" src="https://github.com/user-attachments/assets/c04520a1-9c94-4f90-9fa8-def941e90687" />

# SSD→ Solid State Drive
* Data is stored in an array of memory cells

## Advantages of SSD over HD
* Constant seek time (even for random access)
* File Fragmentation not an issue!
* No moving parts, shake all you want!
> No mechanical failure problems
> Fast startup time (no spin up)
> No motor noise
* Lighter in weight
* Low power

# SSD problem areas
* Overwriting process is complicated & expensive
> read-erase-modify-write cycle
> SSDs don’t delete data just write over them
* Cells have limited life/cycles
> Wear leveling must be used
* Data recovery issues
* Data carving issues
* Power faults can cause data loss or worse, a bricked device! 

SSD Internals
* Flash based storage
> NAND flash
* Controller

* (The popular functions and features decided by the controller include reading, writing, error checking, erasing, garbage collection, encryption, wear-levelling, overprovisioning, and RAISE (Redundant Array of Independent Silicon Elements)
* The new design achieved this target by only allowing multiple cells to be erased and programmed instead of individual cells. This not only gives the density benefits of EPROM and the electrically-reprogrammable benefits of E2PROMs, it also results in faster access times: it takes less time to issue a single command for programming or erasing a large number of cells than it does to issue one per cell.) 

<img width="407" height="318" alt="{F8E4ADE7-CD8C-4671-98BA-42C3D0944E68}" src="https://github.com/user-attachments/assets/349eb6f9-20d7-4678-bbcd-0b88d16eb988" />

<img width="496" height="236" alt="{1B839F71-57D1-4D65-870B-414ADA95BFCE}" src="https://github.com/user-attachments/assets/0e187b7f-7474-493b-9199-95bb0bdd1d1f" />

## SSD Internals - Data Storage
* Data is written in blocks & pages
> Mapping to LBA (sectors) is maintained
* 1 page is 512 bytes
* Sections are sectors, sections make pages, pages make blocks

<img width="497" height="325" alt="{F45CF9F3-F310-47D7-A7A1-4D32EF39FD54}" src="https://github.com/user-attachments/assets/b41dd013-d74f-4830-9d51-c266a54fc42a" />

## Erasing and Write Amplification
* Write is fast
> But rewrite/overwrite involves additional erasing step
> Entire Blocks (not pages or sections) must be erased!
* When you erase data you have to delete a whole block (over a megabyte)
* All pages that are not being edited but still in use will be moved into buffer before block is erased
* Time consuming**** 
> Doing this process everytime you need to edit data will be a tedious process

## Optimize Strategies

<img width="547" height="384" alt="{7C9D8872-7F46-4DD9-96B9-89B3F4AF7E3A}" src="https://github.com/user-attachments/assets/ae86474b-7d1e-4357-b9e0-da14337f1823" />

<img width="668" height="350" alt="{9E30DA0A-6CA8-4DB7-A0E3-049D0F415A6C}" src="https://github.com/user-attachments/assets/507301a3-900b-4f6e-80a1-dc18744a74bc" />

## Garbage Collection: 
* Mark pages stale and use F-J to store edited data
* File is edited again but new content must be saved - out of pages
* Use a new block (block 300)
* Mark 544 stale and safe to erase

<img width="651" height="449" alt="{57510027-50BF-4647-AF4D-2C5884415F49}" src="https://github.com/user-attachments/assets/a457231d-df1e-4e2f-927c-a55f32afd389" />

## The Trim command: 
* Process of deleting data
* On a normal ssd you dont delete data but rather mark it as deleted
* File Deletion on a normal HDD
> File is marked as deleted in the File system’s database
> HDD has no clue which sectors are freed up
> TRIM marks data blocks as stale
* SSDs need to know this info..
> Modern OS have support for this command
> > Windows 7 +
> > Mac OSX 10.6.8 +
> > Android 4.3 +
> > Linux kernel 2.6.28 +

## Over Provisioning
* Individual memory cells have limited read/write cycles
> Few thousand cycles (5000 – 50000)
* Like hard disks
> SSDs have extra capacity not accessible by normal users
* Unlike hard disks
> Approx. 10-25% more storage than stated capacity
> Overprovisioned areas are continuously used
* Using ssd to fullest extent

## Forensics on HDD, SSD (Paper)
* How are you running into issues when you are …
1. Imaging (forensic data copy) issues?
2. Access to Deleted files?
3. Built-in encryption?

# VOCAB 
* Partitions → space not being utilized by the hard drive
* Unallocated space → Not holding active data/ being formatted within a partition
* Slack space → You have a partially full block ( not using every bit of space, free space)
