# TicketRWS

Working with anything ticket-related. Get reports, tickets, messages, attachments and reply to tickets.

## Search Tickets

```php
public Collection TicketRWS::search ( string $type, string $status [, boolean $summary = false ] )
```
Retrieve all tickets matching the given type and/or status (just set the parameter to `NULL` to omit it).
If `true`is passed as second parameter only the tickets’ meta data are retrieved.

Returns `FALSE` if no tickets match the conditions.

See [Ticket types & stati](https://www.arin.net/resources/restfulpayloads.html#ticket)

## Get Ticket

```php
public Ticket TicketRWS::read ( Ticket $ticket [, bool $msgRefs = false ] )
```
Retrieves a _Ticket_ payload. If `true`is passed as second parameter, the messages and attachments are only referenced.

The ticket number is without the "ARIN-" prefix unlike the numbers shown in your ARIN account (you can see it correctly in the ticket’s URL, though).

## Get Ticket Summary

```php
public Ticket TicketRWS::summary ( Ticket $ticket )
```
Retrieves a _Ticket_ payload without any messages whatsoever. Essentially a bunch of ticket meta information.

## Update Ticket

```php
public Ticket TicketRWS::update ( Ticket $ticket [, bool $msgRefs = false ] )
```
Close a resolved ticket. (Well, that is the only allowed action …)

Returns a _Ticket_ payload. If `true`is passed as second parameter, the messages and attachments are only referenced.

## Add Ticket Message (reply)

```php
public Ticket TicketRWS::addMessage ( Ticket $ticket , Message $message )
```
Add a message in reply to a ticket. Returns the created message resource.

## Get Ticket Message

```php
public Ticket TicketRWS::getMessage ( Ticket $ticket , integer $position )
```
Get the n-th message of the ticket. The ticket (obviously) has to be fetched in reference mode for that.

## Get Ticket Attachment

```php
public Ticket TicketRWS::getAttachment ( Ticket $ticket , integer $msgPos, integer $attPos )
```
Get the m-th Attachment of n-th message of the ticket. The ticket (obviously) has to be fetched in reference mode for that.

Note: should I ever get hold of a suitable real-world ticket payload I can think of a way to get the three required ids more comfortably (if attachment reference ids were unique, the message id would not be a necessary parameter).

## Reports

```php
public Ticket TicketRWS::report ( [ mixed $resource ] )
```
Request a report about:
- your account’s associations (no parameter)
- network report (IP or _NetBlock_ payload (available form the _Net_ payload))
- reassignment report (_Net_ payload)
- ASN report (AS number or _originAS_ element from the _Net_ payload)

See [ARIN Reports](https://www.arin.net/resources/restfulmethods.html#reports)