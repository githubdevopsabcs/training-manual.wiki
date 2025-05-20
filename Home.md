Welcome to the training-manual wiki!

2-day workshops -- 3 hours per day

[All Template Repositories](https://github.com/orgs/githubdevopsabcs/repositories?q=visibility%3Apublic+archived%3Afalse)
![image](https://github.com/user-attachments/assets/4058e742-7b7b-49b3-b2be-ebaff4d01178)


# Completed Labs

1. [Developer](https://github.com/devopsabcs-engineering/gh-abcs-developer-emmanuelknafo)
![image](https://github.com/user-attachments/assets/eb0575be-a012-424a-aca6-193a5089bb21)
1. [Admin](https://github.com/devopsabcs-engineering/gh-abcs-admin-emmanuelknafo)
![image](https://github.com/user-attachments/assets/e0f8f1c4-7a72-4076-912f-24aedcf275c4)
1. [Actions]()

# Teaching Guides

1. [GHAS Developer Training #27](https://github.com/ps-resources/es-offerings-assets/discussions/27) OR [ALTERNATE](https://github.com/devopsabcs-engineering/gh-abcs-developer-emmanuelknafo)
1. [GitHub Admin Training (GHEC) #21](https://github.com/ps-resources/es-offerings-assets/discussions/21)
1. [GitHub Actions Fundamentals #16](https://github.com/ps-resources/es-offerings-assets/discussions/16)

# Training Wikis

1. [Developer](https://github.com/githubdevopsabcs/training-manual/wiki/GitHub-Developer-Training)
1. [Admin](https://github.com/githubdevopsabcs/training-manual/wiki/GitHub-Admin-Training)
1. [Actions Fundamentals](https://github.com/githubdevopsabcs/training-manual/wiki/GitHub-Actions-Fundamentals-Training)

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
   - You’ll be prompted to add a TXT record to your DNS.

4. **Automation**:
   - For production, automate renewals using DNS plugins or scripts (e.g., `certbot-dns-route53`, `certbot-dns-cloudflare`, or `posh-ACME` for PowerShell).

---

