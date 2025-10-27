# OIDC-IdP

Para esta parte vamos a utilizar la documentación en [Understanding identity provider configuration](https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/authentication_and_authorization/understanding-identity-provider) y la específica de OIDC [Configuring an OpenID Connect identity provider](https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/authentication_and_authorization/configuring-identity-providers#configuring-oidc-identity-provider)


Se pueden seguir los ejemplos de [Configure Microsoft Entra ID as an OIDC identity provider for ARO with cli](https://cloud.redhat.com/experts/idp/azuread-aro-cli/) y [Configure Microsoft Entra authentication for an Azure Red Hat OpenShift cluster](https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-cli) o [Configure Microsoft Entra authentication for an Azure Red Hat OpenShift cluster using Azure portal](https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-ui)

Para los "Group Claims" tenemos también [Configure ARO to use Microsoft Entra ID Group Claims](https://cloud.redhat.com/experts/idp/group-claims/aro/) con el detalle de lo que hay que hacer en el Entra ID (documentación en [Configure group claims for applications by using Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims))


## Steps
0. Environment variables
```bash
domain=
oidcidpname=
appDisplayName=cpiedraf-cloud-auth
```

1. Define `oauthCallbackURL`
```bash
oauthCallbackURL=https://oauth-openshift.apps.${domain}/oauth2callback/${oidcidpname}
```

2. Create a Microsoft Entra application for authentication
```bash
# y el --sign-in-audience ?
appId=$(az ad app create --display-name ${appDisplayName} --web-redirect-uris $oauthCallbackURL --query appId --output tsv)

#
# este password es válido por 1 año
# alternativas para la conexión?
clientSecret=$(az ad app credential reset --id ${appId} --query password --output tsv)

tenantId=$(az account show --query tenantId --output tsv)
```

3. Create a `manifest-optional-claims.json` to define optional claims
```bash
cat > manifest-optional-claims.json<< EOF
{
  "idToken": [
    {
      "name": "email",
      "source": null,
      "essential": false,
      "additionalProperties": []
    },
    {
      "name": "upn",
      "source": null,
      "essential": false,
      "additionalProperties": []
    }
  ]
}
EOF
```

4. Update the Microsoft Entra application's optionalClaims with a manifest
```bash
az ad app update --id $appId --optional-claims @manifest-optional-claims.json
```

5. Update the Microsoft Entra application scope permissions
```bash
#
# User.Read
#
az ad app permission add --api 00000003-0000-0000-c000-000000000000 --api-permissions e1fe6dd8-ba31-4d61-89e7-88639da4683d=Scope --id ${appId}
#
# Hacen falta más?
#
# read email
az ad app permission add --api 00000003-0000-0000-c000-000000000000 --api-permissions 64a6cdd6-aab1-4aaf-94b8-3cc8405e90d0=Scope --id ${appId}
# read profile
az ad app permission add --api 00000003-0000-0000-c000-000000000000 --api-permissions 14dad69e-099b-42c9-810b-d002981feec1=Scope --id ${appId}
#


```

6. Create Secret
In OCP as cluster admin
```bash
oc create secret generic openid-client-secret-azuread --namespace openshift-config --from-literal=clientSecret=$clientSecret
```

7. Create `cluster-oauth.yaml`
```bash
cat > cluster-oauth.yaml<< EOF
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: ${oidcidpname}
    mappingMethod: claim
    type: OpenID
    openID:
      clientID: ${appId}
      clientSecret:
        name: openid-client-secret-azuread
      extraScopes:
      - email
      - profile
      extraAuthorizeParameters:
        include_granted_scopes: "true"
      claims:
        preferredUsername:
        - email
        - upn
        name:
        - name
        email:
        - email
      issuer: https://login.microsoftonline.com/${tenantId}
      issuer: https://login.microsoftonline.com/${tenantId}/v2.0
EOF
```

8. Apply
```bash
oc apply -f cluster-oauth.yaml
```
