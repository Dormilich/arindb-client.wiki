# ARIN RESTful Methods

## delegation

### Get & Modify Delegation

/delegation/DELEGATIONNAME

    GET             - / Delegation
    PUT    Delegation / Delegation

### Add & Delete Nameserver

/delegation/DELEGATIONNAME/nameserver/NAMESERVER

    POST            - / Delegation
    DELETE Delegation / Delegation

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
