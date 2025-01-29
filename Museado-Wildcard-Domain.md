# Set up wildcard domain 
## Cloudflare
Press [Add record] -> Type [A] -> Name [*] -> IPv4 address -> [5.161.107.103] -> Proxy status [it easy to handle https] -> Press [Save]. That's it.
## Dokku https://dokku.com/docs/configuration/domains/
```
domains:add <app> <domain> [<domain> ...]      # Add domains to app

dokku domains:add mus *.museado.org
```
you can check if wildcard domain is attached or not
```
 dokku domains:report mus
=====> mus domains information
       Domains app enabled:           true
       Domains app vhosts:            mus.survos.com museado.org www.museado.org *.museado.org
       Domains global enabled:        true
       Domains global vhosts:         survos.com
```
