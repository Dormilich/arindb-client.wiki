# ARIN RESTful Methods

## delegation

### Get & Modify Delegation

/delegation/DELEGATIONNAME

    GET             - / Delegation
    PUT    Delegation / Delegation

Test status: OK

### Add & Delete Nameserver

/delegation/DELEGATIONNAME/nameserver/NAMESERVER

    POST            - / Delegation
    DELETE          - / Delegation

Test status: OK

### Delete All Nameservers

/delegation/DELEGATIONNAME/nameservers

    DELETE          - / Delegation

Test status: OK

## network

### Get, Delete & Modify Network

/net/NETHANDLE

    GET             - / NET
    DELETE          - / Ticketed Request
    PUT           NET / NET

Test status: OK

### Get Delegations

/net/NETHANDLE/delegations

    GET             - / Payload List (Delegation)

Test status: functionality not implemented

### Create Recipient ORG

/net/PARENTNETHANDLE/org

    POST          ORG / ORG

Test status: OK

### Create Recipient Customer

/net/PARENTNETHANDLE/customer

    POST     Customer / Customer

Test status: OK

### Reassign Network

/net/PARENTNETHANDLE/reassign

    PUT           NET / Ticketed Request

Test status: OK

### Reallocate Network

/net/PARENTNETHANDLE/reallocate

    PUT           NET / Ticketed Request

Test status: working on it

## poc

### Get, Delete & Modify POC

/poc/POCHANDLE

    GET             - / POC
    DELETE          - / POC
    PUT           POC / POC

Test status: OK

### Create POC

/poc<br>
/poc;makeLink=true

    POST          POC / POC

Test status: partial (didn’t test unlinked POCs)

### Add Phone

/poc/POCHANDLE/phone

    PUT         Phone / Phone

Test status: OK

### Delete Phone

/poc/POCHANDLE/phone/NUMBER<br>
/poc/POCHANDLE/phone/type=TYPE<br>
/poc/POCHANDLE/phone/NUMBER;type=TYPE

    DELETE          - / Payload List

Test status: OK

### Add & Delete Email

/poc/POCHANDLE/email/EMAIL

    POST            - / POC
    DELETE          - / POC

Test status: OK

## customer

### GET, Delete & Modify

/customer/CUSTOMERHANDLE

    GET             - / Customer
    DELETE          - / Customer
    PUT      Customer / Customer

Test status: OK

## ticket

    MSGREF := true|false    default: false

### Add Message

/ticket/TICKETNUMBER/message

    PUT       Message / Message

Test status: untested

### Get & Modify Ticket

/ticket/TICKETNUMBER?msgRefs=MSGREFS

    GET             - / Ticket
    PUT        Ticket / Ticket

Test status: untested

### Modify Status

/ticket/TICKETNUMBER

    PUT "/rest/ticket/TICKETNUMBER/ticketStatus/TICKETSTATUS?apikey=APIKEY&msgRefs=MSGREFS" / Ticket

Test status: functionality not implemented, update Ticket instead

### Get Ticket Summary

/ticket/TICKETNUMBER/summary

    GET             - / Ticket

Test status: untested

### Get Ticket List

/ticket;ticketType=TICKETTYPE<br>
/ticket;ticketStatus=TICKETSTATUS<br>
/ticket;ticketType=TICKETTYPE;ticketStatus=TICKETSTATUS

    GET             - / Payload List

Test status: untested

### Get Ticket Summary List

/ticket/summary;ticketType=TICKETTYPE<br>
/ticket/summary;ticketStatus=TICKETSTATUS<br>
/ticket/summary;ticketType=TICKETTYPE;ticketStatus=TICKETSTATUS

    GET             - / Payload List

Test status: untested

### Get Message

/ticket/TICKETNUMBER/message/MESSAGEID

    GET             - / Ticket

Test status: untested

### Get Attachment

/ticket/TICKETNUMBER/message/MESSAGEID/attachment/ATTACHMENTID

    GET             - / Response

Test status: untested

## roa

### Create

/roa/ORGHANDLE;resourceClass=RESOURCECLASS

    POST          ROA / Ticket

Test status: functionality not implemented

## report

### ASN Report

/report/whoWas/asn/ASNUMBER

    GET             - / Ticket

Test status: untested

### NET Report

/report/whoWas/net/IPADDRESS

    GET             - / Ticket

Test status: untested

### Association Report

/report/associations

    GET             - / Ticket

Test status: untested

### Reassignment Report

/report/reassignment/NETHANDLE

    GET             - / Ticket

Test status: untested

## org

### Get, Delete & Modify ORG

/org/ORGHANDLE

    GET             - / ORG
    DELETE          - / ORG
    PUT           ORG / ORG

Test status: OK

### Create ORG

/org

    POST          ORG / Ticket

Test status: untested

### Add & Remove POC

/org/ORGHANDLE/poc/POCHANDLE;pocFunction=POCFUNCTION

    DELETE          - / ORG
    PUT             - / ORG

Test status: functionality not implemented

## Notes

Answers from questioning the ARIN support.

### Net

> Can a Net contain more than one NetBlock?

A network can contain more than one net block. This occurs when the network’s range spans multiple CIDR prefixes. As an example, if you were to reassign 192.206.63.0 - 192.206.63.47 to a customer, that would be represented with two netBlocks since the CIDR representation is 192.206.63.0/27 and 192.206.63.32/28. Each CIDR prefix would have its own netBlock value. That’s the only case in which a single net should contain multiple netBlock values. I’m not sure what would happen if you tried to create a net with multiple netBlock values even though it could be expressed as a single CIDR prefix. I’d assume it would fail, but I’ve never actually tried it.

### Customer

> What are the minimum requirements for creating a Customer resource?

The minimum requirements are a customer name and street address. Breaking that down into constituent parts: a customer name is always required and is a single field, but the specific requirements of the street address are dependent on the country code. If you specify the country code as US or CA, a state/province (iso3166-2) and postalCode are required along with the other obvious values that correlate to a street address. For all other country codes, the iso3166-2 and postalCode fields may be included but are not required. 

### Org

> What are the minimum requirements for creating an Org resource?

As with the customer record, the iso3166-2 and postalCode values are required if the countryCode is US or CA along with all other street address related fields. For all other country codes, all of the street address values aside from iso3166-2 and postalCode are required. orgName is required. You must specify one and only one admin contact, at least one technical contact, and at least one abuse contact in the pocLinks field. Also, as with the customer record, when multiple equivalent subfields exist within a field, you should be able to include just one of them. Note that this behavior generally applies to all payloads. As an example, for a net, you should be able to include just the net range since the CIDR prefixes can be derived from the net range. 

> What’s the purpose of the dbaName field?

The dbaName field is really more for organizations that are applying directly to ARIN for resources, although it exists and can be used for reassignments. Its purpose is to allow an organization to provide a legal name for use in ARIN internal business - for example, when signing the registration services agreement - while having the dbaName value appear on the organization’s public records. As an example, Intuit Inc. might be the company’s legal name, but they might have registered a dba (doing business as) name of TurboTax because that’s the brand name under which they conduct business. They’d specify the legal name in the orgName field and the dba name in the dbaName field. All of their Whois records would reflect the dbaName field. 

### Poc

> What are the minimum requirements for creating a Poc resource?

For street addresses, it’s the same as customer/org. All are required unless the country code is something other than US/CA, in which case postalCode and iso3166-2 are optional. The other required fields are: 

- at least one email 
- contact type 
- company name (if the contact type is ROLE) 
- first name (if the contact type is PERSON)
- last name 
- at least one phone 
