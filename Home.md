## Storage media 
* In general, mass storage tech are grouped into three broad categories
* > Magnetic media
* > > Hard disks and tapes
* > Non-volatile memory (flash
* > Optical media

## HDD - Various Form Factors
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

Where does that Data reside
* Why more than 1 platter
* > Add more storage
* > As more platters are added to the fixed HHD, the gaps between each disk decreases
* > > More susceptible to vibrations and platter imperfections
* The TREND has been to decrease the number of platters by increasing the area density on each

Sectors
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