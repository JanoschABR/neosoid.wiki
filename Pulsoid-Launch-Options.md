# Pulsoid

The Pulsoid service allows you to use Neosoid with a [Pulsoid](https://pulsoid.net) widget.  
Its identifier is `pulsoid`.

> ## Warning
> When this service is selected, Neosoid will use the Public RPC to access Widget data streams.  
> This is **not officially supported** by the Pulsoid Developers and may get your **account banned**.

## Arguments
The first service argument identifies the Widget to use.  
The widget can be specified using both its URL and ID.

## Examples
`Neosoid.exe 4444 pulsoid 00000000-0000-0000-0000-000000000000`  
`Neosoid.exe 4444 pulsoid https://pulsoid.net/widget/view/00000000-0000-0000-0000-000000000000`  