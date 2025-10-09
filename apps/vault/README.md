To start the vault you need to log into vault

`kubectl exec -it vault-0 -n vault -- /bin/sh`

and then initalize it

`vault operator init`

Then unseal it with 3 of the 5 keys

`vault operator unseal`

```vault login <root password>
vault secrets enable pki
vault secrets tune -max-lease-ttl=8760h pki
vault write pki/root/generate/internal common_name=abelnhome.com ttl=8760h

vault write pki/config/urls \
issuing_certificates="http://vault.default:8200/v1/pki/ca" \
crl_distribution_points="http://vault.default:8200/v1/pki/crl"

vault write pki/roles/abelnhome-dot-com allowed_domains=abelnhome.com allow_subdomains=true max_ttl=72h

vault policy write pki - <<EOF
path "pki*"                        { capabilities = ["read", "list"] }
path "pki/sign/abelnhome-dot-com"     { capabilities = ["create", "update"] }
path "pki/issue/abelnhome-dot-com"   { capabilities = ["create"] }
EOF

vault auth enable kubernetes

vault write auth/kubernetes/config \
kubernetes_host="https://10.96.0.1:443"

vault write auth/kubernetes/role/issuer \
    bound_service_account_names="issuer" \
    bound_service_account_namespaces="vault" \
    policies="pki" \
    ttl=20m
```

And using kubectl: `kubectl create serviceaccount issuer`
