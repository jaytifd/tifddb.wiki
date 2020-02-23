# TIFD DB App features

## Admin interface
* Edit all db tables with constants (list of cabins, prices, shirt sizes, etc)
* Edit the generic camp registration email with WYSIWYG editor
* Replicate the interface used for recording payments
* Allow registrar to change addresses, camp registration fields, etc

## Registration form
* People should be able to register and pay online.  
* Registrations should go into some kind of approval queue (similar to current process)
* When payment is verified and housing picked registration is _approved_ (likely just a field flips in the db)
* After approval send camper(s) a camp welcome email
* improve phone number collection
* improve diet categories (vegan/vegetarian)

## Registrar view
    * Review and approve a list of pending camp registrations
    * fix any obvious errors in regform
    * detect if a regform contains a new address (i.e. need to create a new "memunit" field for this camper)
    * new address detection should be good enough to deal with accidental address changes or typos (leaving out "street" for example)
    * deal person who was part of memunit now has own address (child moves out and gets new address. )
    * When approving camp registrations have an option to create a new memunit from the registration
    * display prior years' registration


## Reports
* Generate a "mailing label" list for mailing out newsletters
* Camp reports 
    * Housing report
    * Diets
    * Camp Roster
    * Musicians
    * Name Badges
* [Deposit Slip Stuff?](https://i.imgur.com/TPitPQc.png)
## Other
* Easy At-camp check-in interface.  Possobly let people check themselves in via ipad?
* Provide a means for people to create accounts and pull in info from last year

# TODO
* investigate membership_memunit.flags field
* simplify membership_person.age, membership_person.agecategory, membership_person.dateofbirth - eliminate everything except dob but make sure not reports are using agecategory or age
* agecategory is more like member status - contains strings like "deceased" and "inactive"
* simply the regform/camper tables
* Include phone type option?  cell/work/home
* do something about old/historical options - for example "Private room" housing pref which is still tied to old registrations.
* fix the stupid bug with the camp roster publishing kids' phone numbers.
    memunit has a "home phone field"
    but only in the person table is there an option to not publish contact info
    so what happens with home phone when person1 from family1 chooses publish and person2 chooses don't publish?


# Current DB tables

[More info on the DB tables](https://raw.githubusercontent.com/jaytifd/tifddb/master/camptables.txt)

## Constants

| Name | Notes  | 
|---|---|
|tblAgeCategories|Eliminate and calulate from DOB
|  tblConstantsCamp | Prices for camp  | 
|tblHelp | Empty? |
| tblHousingChoices| What kind of Dorm/PrivateCabin/etc |
|tblHousingRooms | Cabin / room number|
|tblHousingType | Dorm/PrivateCabin/PrivateRoom|
|tblMembershipType | REG/FAM/LIFETIME,etc|
|tblConstantsMembership | Empty?|
|tblScholarReason| Bobbi,Kitchen,etc
|tblT-shirts| list of sizes

## Member & Camp data

| Name | Type  | 
|---|---|
|tblMemUnit| The ROOT of the db, everything is keyed off this field. "family name" and address, homephone, membertype, memberyear, current, newsletter flags
|tblPerson|^-- people (keyed to **MemUnit**. primary flag, person's contact into, public or not)
|tblRegForm|^-- Half of the Registration form info - keyed to **MemUnit**. Camp stuff... housing pref, payment info
|tblCamper |       &nbsp;&nbsp;&nbsp; ^--- Other half of the Registration form info.  Keyed to **RegForm**.  Has other half of registration info.

       
## payment data
| Name | Type  | 
|---|---|
|tblPayments| Keyed to both **MemUnit** and **Regform**.  MemID and RegID are never NULL, but sometimes RegID is "0".  I assume that means that payments received via a registration form get tied to the RegID and linked to MemID.  Payments accepted for just membership don't have a RegID.
|tblDepositOperations| not used?

