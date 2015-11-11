# CommonRWS

Reads, creates, adds, updates, or deletes a resource—or a part of it. Works on any payload object that is not controlled through tickets. That is:
- Org (an organisational body)
- Poc (point-of-contact)
- Net (a network resource)
- Customer (a sub-resource to networks)
- Delegation (DNS data)

## Get Resource

```php
public Payload CommonRWS::read ( Payload $payload )
```
Retrieves a payload by its lookup key (_handle_ for _Customer_, _Net_, _Org_, and _Poc_ and _name_ for _Delegation_).
The objects don’t need to be valid, assigning the key suffices: `$payload = new Net('net-handle');`.

## Update Resource

```php
public Payload CommonRWS::update ( Payload $payload )
```
Updates a _Customer_, _Net_, _Org_, _Poc_, or _Delegation_ payload. There are some basic constraints on the validity of the objects, based on the ARIN REST documentation.

## Delete Resource

```php
public Payload CommonRWS::delete ( Payload $payload [, mixed $resource ] )
```
Deletes a payload directly or, if a resource is added, the resource belonging to the given payload. The payload objects don’t need to be valid, assigning the key suffices

Returns the deleted payload or the modified payload if one of its sub-resources was removed. Returns a _TicketedRequest_ for a _Net_ payload (which contains either the _Net_ or a _Ticket_ …)

Valid options for a delete call:
- Customer              => customer resource
- Net                   => network resource
- Org                   => org resource
- Poc                   => poc resource
- Poc + Phone           => phone number with that type
- Poc + PhoneType       => all phone numbers with that type
- Poc + 'type'          => all phone numbers with that type
- Poc + 'phone number'  => phone number
- Delegation            => all nameservers
- Delegation + 'server' => specified nameserver

## Create Resource

```php
public Payload CommonRWS::create ( Payload $payload [, mixed $resource ] )
```
Creates a _Customer_, _Net_, _Org_, or _Poc_ payload. There are some basic constraints on the validity of the objects, based on the ARIN REST documentation.

Returns the created resource. Returns a _TicketedRequest_ for a _Net_ payload (which contains either the _Net_ or a _Ticket_ …) and a _Ticket_ for a non-allocation _Org_.

Valid options for a create call:
- Net                            => network
- Org                            => org
- Org + Net                      => org for reallocation
- Org + 'parent-net-handle'      => org for reallocation
- Customer + Net                 => customer for reassignment
- Customer + 'parent-net-handle' => customer for reassignment
- Poc [ + false ]                => immutable Poc
- Poc + true                     => editable Poc

Note: creating a network resource the Net payload must contain:
- the network’s parent net handle
- the reassignment customer handle or reallocation org handle

that is, you have to create the respective customer/org resource beforehand

## Modify Resource / Add Sub-resource

```php
public Payload CommonRWS::add ( Payload $payload , mixed $resource )
```
Add a sub-resource to a _Poc_ (phone, email) or _Delegation_ (nameserver) resource.

Returns the modified resource.

Valid options for an add call:
- Poc + Phone               => phone
- Poc + 'email'             => email
- Delegation + 'server'     => nameserver
