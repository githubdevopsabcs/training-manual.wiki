# Trial

![image](https://github.com/user-attachments/assets/949e9f6c-dda6-441e-96be-1db5127fd5a7)

## Prerequisites

1. need 64GB of RAM in hyper-v
<img width="817" alt="image" src="https://github.com/user-attachments/assets/bbaa6d84-914f-4621-a146-e5b482052534" />

## Test

1. try https://github.devopsabcs.com
![image](https://github.com/user-attachments/assets/4a45c48c-04dd-49e1-b9c8-1746c5bd32e2)
1. will take a very long time
![image](https://github.com/user-attachments/assets/a1e76be4-f8c4-4ce0-bf7a-37baaf49c09e)

### Create admin account

1. again
![image](https://github.com/user-attachments/assets/2574d870-9dba-4828-bdbd-37cfb71e5176)
1. then
![image](https://github.com/user-attachments/assets/01251755-a637-4d56-90cd-3837c6f60547)

### set up first org

1. such as
![image](https://github.com/user-attachments/assets/d15df33d-dc44-4cfe-b93b-8ba4c5f18a5a)

### create your first repo

1. as
![image](https://github.com/user-attachments/assets/aa28f07c-b46f-44ff-a6e4-226501079d0d)

## Check out pre-created artifacts

1. such as orgs
![image](https://github.com/user-attachments/assets/28a3a362-f555-4e5f-a576-5c86024670ca)
1. standard actions source code
![image](https://github.com/user-attachments/assets/4bb59acd-defc-4d7d-86dc-b1011a2e1199)

### security actions

1. in the other organization
![image](https://github.com/user-attachments/assets/126e2621-f327-4937-affb-c68814010d3f)

## GitHub Connect

1. to connect onprem to GEC
![image](https://github.com/user-attachments/assets/de9d0764-6764-43c2-a8c1-10f6d7948ece)

## Storage

### On Prem

1. disks
![image](https://github.com/user-attachments/assets/f3703124-4e97-4625-b5aa-ebd82bc3a9c6)

### In the cloud

1. on azure storage
![image](https://github.com/user-attachments/assets/d4750175-37a5-4c66-b774-01d414165025)
1. packages will be stored here:
![image](https://github.com/user-attachments/assets/bb1fbda4-510b-427d-833d-6791bd6e60e9)

## Install Runners

1. on windows
![image](https://github.com/user-attachments/assets/4a1f306f-c113-4b7d-b579-1a611253f2dc)
1. register the runner
![image](https://github.com/user-attachments/assets/38049cfb-c127-4b56-8853-c32547fee0bf)

# Troubleshooting

```
fatal: unable to access 'https://github.devopsabcs.com/devopsabcs-ges/first-on-prem-repo/': SSL certificate problem: self-signed certificate
```
![image](https://github.com/user-attachments/assets/ad9ea1f1-e9fc-4aa7-82ba-8ff22de3b389)

## ssh to management console

1. as
```Bash
ssh -p 122 admin@github.devopsabcs.com
```
![image](https://github.com/user-attachments/assets/b5051768-e1a7-4159-a76b-8ff28b862e5e)
1. should work
![image](https://github.com/user-attachments/assets/1b74e95d-81c6-4f2e-b684-b7fb12a3e0b2)
1. can try https://docs.github.com/en/enterprise-server@3.17/admin/configuring-settings/hardening-security-for-your-enterprise/configuring-tls

## request letsencrypt cert

1. may need to fix firewall
![image](https://github.com/user-attachments/assets/363d1c64-12d4-464c-8828-c2f348cb1df8)
1. request tls cert
![image](https://github.com/user-attachments/assets/9b4a7f19-222f-49a0-9604-5f2abe6abece)

## cert trust issue now resolved

1. like with Digicert
![image](https://github.com/user-attachments/assets/ba678cb4-a70c-4b78-85f2-44546cfb1539)

## pipelines should now be green

1. pipes now green
![image](https://github.com/user-attachments/assets/85ded473-187d-4411-a36b-454e48ab5ec0)
1. all later runs are green
![image](https://github.com/user-attachments/assets/58c9c6cc-53d6-4b8a-9d2a-98ba8a0559cb)

## letsencrypt cert

1. as seen in management console
![image](https://github.com/user-attachments/assets/cb486819-dd79-4a0d-8d47-da4611654733)

## multi-san needed for packages

https://docs.github.com/en/enterprise-server@3.17/packages/quickstart
https://community.letsencrypt.org/t/hostname-ip-does-not-match-certificates-altnames/210780


# DNS challenge for Letsencrypt wildcard cert

To create a Let's Encrypt wildcard certificate, you’ll need to use the DNS-01 challenge method, which proves domain ownership by adding a specific DNS record. Here's a step-by-step guide tailored to your role as a Senior Cloud Solution Architect, incorporating both internal resources and best practices from the web:

---

### ✅ Internal Guidance

From internal documentation like Creating wildcard certificates [1](https://eng.ms/docs/experiences-devices/m365-core/ic3/operator-experiences/a4o-max-uc-clients/max-engineering/archive/metacomarchive/featuresarchived/maxmicroonefamilyu1fsolution/testrigs/maxproducttestingrigs/creating_wildcard_certificates), the process typically involves:

1. **Using Certbot with DNS Plugins**:
   - For AWS Route 53, the command might look like:
     ```bash
     sudo certbot certonly \
       --server https://acme-v02.api.letsencrypt.org/directory \
       --dns-route53 \
       -d "*.yourdomain.com"
     ```
   - This command requests a wildcard certificate for `*.yourdomain.com` using the DNS-01 challenge via Route 53.

2. **Certificate Storage**:
   - Certificates are stored under `/etc/letsencrypt/archive/yourdomain.com/`.
   - You can copy them out using:
     ```bash
     sudo cp -r /etc/letsencrypt/archive/yourdomain.com ./certs
     ```

3. **Wildcard Scope**:
   - Wildcard certificates only cover one subdomain level (e.g., `*.example.com` covers `app.example.com` but not `api.dev.example.com`).

---

### 🌐 Web-Based Best Practices

According to [[DigitalOcean's tutorial](https://www.digitalocean.com/community/tutorials/how-to-create-let-s-encrypt-wildcard-certificates-with-certbot)](https://www.digitalocean.com/community/tutorials/how-to-create-let-s-encrypt-wildcard-certificates-with-certbot) [[2]](https://www.digitalocean.com/community/tutorials/how-to-create-let-s-encrypt-wildcard-certificates-with-certbot)(https://www.digitalocean.com/community/tutorials/how-to-create-let-s-encrypt-wildcard-certificates-with-certbot):

1. **DNS Setup**:
   - Ensure a wildcard DNS record exists:
     ```
     *.example.com. 3600 IN A 203.0.113.1
     ```

2. **Install Certbot**:
   - On Ubuntu:
     ```bash
     sudo snap install core; sudo snap refresh core
     sudo snap install --classic certbot
     sudo ln -s /snap/bin/certbot /usr/bin/certbot
     ```

3. **Run Certbot with DNS Plugin**:
   - For manual DNS:
     ```bash
     sudo certbot -d "*.example.com" --manual --preferred-challenges dns certonly
     ```
In our case what works
```bash
sudo certbot certonly --manual --preferred-challenges dns --key-type rsa -d github.devopsabcs.com -d "*.github.devopsabcs.com"
```
![image](https://github.com/user-attachments/assets/84867f2a-7b26-41b7-833f-85822b64044c)

   - You’ll be prompted to add a TXT record to your DNS.

![image](https://github.com/user-attachments/assets/71e8a9d6-338f-4a39-988a-0ad8ad080ca7)


4. **Automation**:
   - For production, automate renewals using DNS plugins or scripts (e.g., `certbot-dns-route53`, `certbot-dns-cloudflare`, or `posh-ACME` for PowerShell).

---

# It Works

the cert
![image](https://github.com/user-attachments/assets/b917bef2-6f24-47b2-9078-152f1e986b77)

SAN with wildcard
![image](https://github.com/user-attachments/assets/fda84ce0-cd2e-4144-babe-55a06435fd0e)

## Try package pipeline again

![image](https://github.com/user-attachments/assets/4503cc57-73db-447d-9cb1-437e7db8710c)

## getting 403 but no cert issue

```
npm notice
npm notice package: second-repo@1.0.0
npm notice Tarball Contents
npm notice 1.2kB .github/workflows/ci.yml
npm notice 797B .github/workflows/release-package.yml
npm notice 13B README.md
npm notice 31B index.js
npm notice 450B package.json
npm notice Tarball Details
npm notice name: second-repo
npm notice version: 1.0.0
npm notice filename: second-repo-1.0.0.tgz
npm notice package size: 1.3 kB
npm notice unpacked size: 2.5 kB
npm notice shasum: b461c6fd93[8](https://github.devopsabcs.com/devopsabcs-ges/second-repo/actions/runs/23/job/36#step:5:9)b5b362c295a0700faf1f788d4a9ea
npm notice integrity: sha512-PieLJoTBExHK4[...]hkDAxKURXJ/Hw==
npm notice total files: 5
npm notice
npm notice Publishing to https://npm.github.devopsabcs.com/ with tag latest and default access
npm error code E403
npm error 403 403 Forbidden - PUT https://github.devopsabcs.com/login?return_to=https%3A%2F%2Fgithub.devopsabcs.com%2Fsecond-repo
npm error 403 In most cases, you or one of your dependencies are requesting
npm error 403 a package version that is forbidden by your security policy, or
npm error 403 on a server you do not have access to.
npm error A complete log of this run can be found in: C:\WINDOWS\ServiceProfiles\NetworkService\AppData\Local\npm-cache\_logs\2025-05-20T20_23_43_[12](https://github.devopsabcs.com/devopsabcs-ges/second-repo/actions/runs/23/job/36#step:5:13)5Z-debug-0.log
Error: Process completed with exit code 1.
0s
```
![image](https://github.com/user-attachments/assets/d43fcae8-1e79-4a13-bd43-1c879784202d)

doc can be found here: https://docs.github.com/en/enterprise-server@3.17/admin/configuring-packages/getting-started-with-github-packages-for-your-enterprise

# All depends on subdomain isolation

https://docs.github.com/en/enterprise-server@3.16/packages/working-with-a-github-packages-registry/working-with-the-npm-registry

We have it off:
![image](https://github.com/user-attachments/assets/13f47128-4bf2-4f48-88dc-6bec669a90f2)

1. now we
```PowerShell
npm login --scope=@devopsabcs-ges --auth-type=legacy --registry=https://github.devopsabcs.com/_registry/npm/
```
![image](https://github.com/user-attachments/assets/4d2a29c7-adff-4375-8900-e815abab23d2)

# First successful package pushed

## nuget
```
dotnet nuget push .\bin\Release\dotnet-project.1.0.0.nupkg --source "github"
```
![image](https://github.com/user-attachments/assets/250d76e0-69a6-4d22-b725-29312985c4fb)

![image](https://github.com/user-attachments/assets/2430d0aa-67c8-4948-94df-25484aebc89b)

![image](https://github.com/user-attachments/assets/4351e087-98cb-43a1-aee8-9b15aa0de3e2)

finally see it in azure storage
![image](https://github.com/user-attachments/assets/df9e6ebd-2447-48ec-8392-2ba9415329c8)
![image](https://github.com/user-attachments/assets/134716e0-e072-4539-acf5-7bd261094615)

# Enable Subdomain Isolation

Equipped with * certificate we will check
![image](https://github.com/user-attachments/assets/4546785d-e6ce-49f7-86fc-99ef4e2cc1a6)

## works like a charm with local repo and cross repo

![image](https://github.com/user-attachments/assets/93aa239e-a151-42ca-b445-204adbb60090)
![image](https://github.com/user-attachments/assets/ea9906d4-ddb6-4dfb-9e35-c18607919676)

# Push to GitHub Docker Registry

works!!
![image](https://github.com/user-attachments/assets/7a0229cc-37ad-4c3b-af3d-0dc38505b88c)

## Here are the docker images

In Azure Storage!
![image](https://github.com/user-attachments/assets/d96e4740-af45-4e80-9688-f2451e012175)
