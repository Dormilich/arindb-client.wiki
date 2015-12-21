# ARIN RESTful Methods

## delegation

### Get & Modify Delegation

/delegation/DELEGATIONNAME

    GET             - / Delegation
    PUT    Delegation / Delegation

### Add & Delete Nameserver

/delegation/DELEGATIONNAME/nameserver/NAMESERVER

    POST            - / Delegation
    DELETE          - / Delegation

### Delete All Nameservers

/delegation/DELEGATIONNAME/nameservers

    DELETE          - / Delegation

## network

### Get, Delete & Modify Network

/net/NETHANDLE

    GET             - / NET
    DELETE          - / Ticketed Request
    PUT           NET / NET

### Get Delegations

/net/NETHANDLE/delegations

    GET             - / Payload List (Delegation)

### Create Recipient ORG

/net/PARENTNETHANDLE/org

    POST          ORG / ORG

### Create Recipient Customer

/net/PARENTNETHANDLE/customer

    POST     Customer / Customer

### Reassign Network

/net/PARENTNETHANDLE/reassign

    PUT           NET / Ticketed Request

### Reallocate Network

/net/PARENTNETHANDLE/reallocate

    PUT           NET / Ticketed Request

## poc

### Get, Delete & Modify POC

/poc/POCHANDLE

    GET             - / POC
    DELETE          - / POC
    PUT           POC / POC

### Create POC

/poc<br>
/poc;makeLink=true

    POST          POC / POC

### Add Phone

/poc/POCHANDLE/phone

    PUT         Phone / Phone

### Delete Phone

/poc/POCHANDLE/phone/NUMBER<br>
/poc/POCHANDLE/phone/type=TYPE<br>
/poc/POCHANDLE/phone/NUMBER;type=TYPE

    DELETE          - / Payload List

### Add & Delete Email

/poc/POCHANDLE/email/EMAIL

    POST            - / POC
    DELETE          - / POC

## customer

### GET, Delete & Modify

/customer/CUSTOMERHANDLE

    GET             - / Customer
    DELETE          - / Customer
    PUT      Customer / Customer

## ticket

    MSGREF := true|false    default: false

### Add Message

/ticket/TICKETNUMBER/message

    PUT       Message / Message

### Get & Modify Ticket

/ticket/TICKETNUMBER?msgRefs=MSGREFS

    GET             - / Ticket
    PUT        Ticket / Ticket

### Modify Status

/ticket/TICKETNUMBER

    PUT "/rest/ticket/TICKETNUMBER/ticketStatus/TICKETSTATUS?apikey=APIKEY&msgRefs=MSGREFS" / Ticket

### Get Ticket Summary

/ticket/TICKETNUMBER/summary

    GET             - / Ticket

### Get Ticket List

/ticket;ticketType=TICKETTYPE<br>
/ticket;ticketStatus=TICKETSTATUS<br>
/ticket;ticketType=TICKETTYPE;ticketStatus=TICKETSTATUS

    GET             - / Payload List

### Get Ticket Summary List

/ticket/summary;ticketType=TICKETTYPE<br>
/ticket/summary;ticketStatus=TICKETSTATUS<br>
/ticket/summary;ticketType=TICKETTYPE;ticketStatus=TICKETSTATUS

    GET             - / Payload List

### Get Message

/ticket/TICKETNUMBER/message/MESSAGEID

    GET             - / Ticket

### Get Attachment

/ticket/TICKETNUMBER/message/MESSAGEID/attachment/ATTACHMENTID

    GET             - / Response

## roa

### Create

/roa/ORGHANDLE;resourceClass=RESOURCECLASS

    POST          ROA / Ticket

## report

### ASN Report

/report/whoWas/asn/ASNUMBER

    GET             - / Ticket

### NET Report

/report/whoWas/net/IPADDRESS

    GET             - / Ticket

### Association Report

/report/associations

    GET             - / Ticket

### Reassignment Report

/report/reassignment/NETHANDLE

    GET             - / Ticket

## org

### Get, Delete & Modify ORG

/org/ORGHANDLE

    GET             - / ORG
    DELETE          - / ORG
    PUT           ORG / ORG

### Create ORG

/org

    POST          ORG / Ticket

### Add & Remove POC

/org/ORGHANDLE/poc/POCHANDLE;pocFunction=POCFUNCTION

    DELETE          - / ORG
    PUT             - / ORG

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
