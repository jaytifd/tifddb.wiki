# TIFD DB App features

## Admin interface
* Edit db tables (housing choices, payments, shirt sizes, camp costs, etc)
* Edit the camp registration email
* Approve camp registrations
* provide the interface used for recording payments

## Registration form
* User input should go into some kind of approval queue (similar to current)
* When payment is verified registration is approved (likely just a field flips from status=pending to status=approved
* Send a camp registration email


## Other
* At-camp check-in interface -- let people check themselves in via ipad?
* Provide a means for people to create accounts and pull in info from last year


# Current DB tables

## Constants
* tblAgeCategories
* tblConstantsCamp
* tblHelp                <---- not used?
* tblHousingChoices
* tblHousingRooms
* tblHousingType
* tblMembershipType
* tblConstantsMembership  <--- not used?
* tblScholarReason
* tblT-shirts

## member/camp data

* tblPerson
* tblRegForm
* tblCamper
* tblMemUnit
       
## payment data
* tblDepositOperations  <---- not used?
* tblPayments
