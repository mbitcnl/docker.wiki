This is an quick description how to enable OAuth authentication with Microsoft Entra ID on Immich

# Microsoft Entra ID Connect
Create an App registration for Immich with

## Secret ID

<img width="1021" alt="image" src="https://github.com/user-attachments/assets/0397cbde-d1ac-43d3-9f6d-4cc6ab21edfb">

## Web Redirect URIs

Whitelist 2 redirect URIS on Entra ID admin console:

`https://<immich-domainname>/auth/login`

`https://<immich-domainname>api/oauth/mobile-redirect`

<img width="979" alt="image" src="https://github.com/user-attachments/assets/f683af28-bfd0-434c-a7a2-712ed2b04b53">



