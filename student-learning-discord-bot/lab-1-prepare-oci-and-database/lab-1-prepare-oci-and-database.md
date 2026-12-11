# Lab 1: Prepare OCI Compute, Autonomous Database, and HTTPS

## Introduction

Prepare OCI for the bot. Create a Linux host and an Autonomous Database. Download the wallet from the database console. Use Nginx and a Let’s Encrypt IP certificate for HTTPS. You do not need a domain.

Estimated Time: 35 minutes.

### Objectives

In this lab, you will:

- Create an OCI Compute host and restrict administrator access.
- Install system-wide Node.js 24 for the bot service.
- Create an Autonomous Database for agent profiles.
- Download and securely transfer the database wallet.
- Configure Nginx HTTPS on the Compute host and keep the bot port private.
- Confirm the host, database, and network are ready for the bot package.

### Prerequisites

- Completion of the workshop Introduction.
- OCI Console permissions to create a Compute, VCN, and Autonomous Database.
- A secure location for the SSH private key and wallet ZIP.
- A region and compartment with service limits and capacity for these resources.

## Task 1: Create Compute and Network Access

1. Sign in to the [OCI Console](https://cloud.oracle.com/) and open **Compute** > **Instances**. Select **Create instance**.

    ![Open the Create instance page in OCI Console](./images/lab-1-01-create-instance.png)

2. Enter a name such as `discord-bot-host`. Choose the latest **Oracle Linux 9** image available. Node.js 24 is available on Oracle Linux 9.7 or newer. The example uses an Arm-based `VM.Standard.A1.Flex` shape. If your region has no A1 capacity, choose another compatible flexible shape.

    ![Select Oracle Linux 9 as the Compute image](./images/lab-1-02-select-oracle-linux.png)

3. For an Always Free `VM.Standard.A1.Flex` instance, set **2 OCPUs and 12 GB of memory**. If your regional capacity does not allow those values, select the maximum OCPU and memory values available to your tenancy. Lower-capacity instances could have memory issues during the workshop. 

    ![Choose the flexible Compute shape](./images/lab-1-03-select-compute-shape.png)

    ![Set the instance OCPU and memory values](./images/lab-1-04-set-ocpu-memory.png)

4. Under **Networking**, create a VCN if you do not already have one for this workshop. Use a VCN CIDR such as `10.0.0.0/16` and a public subnet CIDR such as `10.0.0.0/24`. Ensure the subnet route table has a route to an Internet Gateway. Associate the primary VNIC of the instance with this subnet.

    ![Create a VCN and subnet for the Compute instance](./images/lab-1-05-create-vcn-subnet.png)

5. Under **Add SSH keys**, choose **Generate a key pair** and download the private key. Or provide a public key you control. Store the private key securely; OCI will not let you download it again.

    ![Generate or provide the SSH public key during instance creation](./images/lab-1-06-configure-ssh-key.png)

6. Review the remaining settings and select **Create**. Wait until the instance state is **Running**.

7. Open the instance details, then follow **Primary VNIC** to the subnet and its attached **Security Lists**.

    ![Open the instance details page](./images/lab-1-07-instance-details.png)

    ![Open the subnet from the instance VNIC details](./images/lab-1-08-open-subnet.png)

    ![Open the security list attached to the subnet](./images/lab-1-09-open-security-list.png)

8. Add an **Ingress Rule** for SSH from your administrator workstation. Use your current public IP with a `/32` mask.

    ![Review ingress rules on the subnet security list](./images/lab-1-10-ingress-rules.png)

    | Field | Value |
    | --- | --- |
    | Source type | CIDR |
    | Source CIDR | `<your-public-ip>/32` |
    | IP protocol | TCP |
    | Destination port range | `22` |
    | Description | `SSH from administrator workstation` |

    Add these web rules:

    | Resource | Ingress rule | Purpose |
    | --- | --- | --- |
    | Compute host | TCP `80` from `0.0.0.0/0` | Nginx serves Certbot checks and redirects HTTP. |
    | Compute host | TCP `443` from `0.0.0.0/0` | Nginx receives Discord HTTPS requests. |

    Do not add an ingress rule for port `3000`. Nginx and the bot run on the same host. Discord Gateway uses outbound connections and needs no inbound rule.

    Keep existing egress rules unless your tenancy has a custom network policy.

9. Check whether the primary VNIC already has a public IPv4 address. If it does, record it for SSH and continue. If the field shows `-`, open **Networking** and select the **Primary VNIC**.

    ![Open Networking and select the instance primary VNIC](./images/lab-1-11-open-primary-vnic.png)

10. On the VNIC page, open **IP administration**. In the private IP row, open the actions menu and select **Edit**.

    ![Edit the primary VNIC private IP settings](./images/lab-1-12-edit-private-ip.png)

11. Select **Reserved public IP**. Create or select a reserved address for this instance; the IP certificate and Discord endpoint depend on a stable address. Keep **Use VCN, subnet or VNIC route table** selected, then select **Update**.

    ![Assign an ephemeral or reserved public IP address](./images/lab-1-13-assign-public-ip.png)

12. Return to the instance details and record the **Reserved Public IPv4 address**. Restrict SSH to your workstation IP as described above. Use this IP directly for the certificate and Discord endpoint; you do not need a domain or DNS record.

## Task 2: Install Node.js and Host Tools

1. Connect to the Compute host using either option below. Both use the private key and reserved public IP from Task 1. After connecting, run the remaining commands in the remote terminal.

    **Option A: VS Code Remote - SSH (optional)**

    1. In VS Code, install Microsoft's [Remote - SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) if it is not already installed.

        ![Microsoft Remote - SSH extension in the Visual Studio Code Marketplace](./images/lab-1-29-remote-ssh-marketplace.png)

    2. Open the **Extensions** view and confirm **Remote - SSH** is installed. Then select **Remote Explorer** in the Activity Bar.

        ![Remote - SSH installed and Remote Explorer available in the Activity Bar](./images/lab-1-30-remote-ssh-installed.png)

    3. In **Remote Explorer**, select **New Remote** (the plus icon). Enter the SSH command below, replacing the private-key path and reserved public IP with the values from Task 1. Use the path syntax for your operating system.

        ![New Remote control in the Remote Explorer panel](./images/lab-1-31-remote-explorer-new-host.png)

        ```bash
        <copy>
        ssh -i ~/Downloads/YOUR_PRIVATE_KEY opc@YOUR_RESERVED_PUBLIC_IP
        </copy>
        ```

    4. Save the connection in your user SSH configuration file, normally `~/.ssh/config`. In **Remote Explorer**, select the saved host under **SSH**. On the first connection, choose **Linux** if prompted and verify the host fingerprint for the instance before connecting.

    5. In the connected VS Code window, select **Terminal > New Terminal** and confirm the prompt identifies the remote `opc` account. Later, select the saved host in **Remote Explorer** to reconnect without re-entering the command.

    **Option B: Laptop terminal (macOS or Linux)**

    ```sh
    <copy>
    chmod 600 ~/Downloads/YOUR_PRIVATE_KEY
    ssh -i ~/Downloads/YOUR_PRIVATE_KEY opc@YOUR_RESERVED_PUBLIC_IP
    </copy>
    ```

    If you saved the key elsewhere, use its actual path. After connecting, verify that your prompt identifies the `opc` account on the Compute host.

2. Install Node.js 24. The initial Node.js 24 Application Stream is available on Oracle Linux 9.7 and later. Install it directly with DNF; a module reset is not needed. See [Oracle Linux 9 Application Streams](https://docs.oracle.com/en/operating-systems/oracle-linux/product-lifecycle/ol9_application_streams.html).

    ```sh
    <copy>
    sudo dnf install -y nodejs
    </copy>
    ```

    If the installation completes successfully, verify Node.js and npm:

    ```sh
    <copy>
    node --version
    npm --version
    command -v node
    </copy>
    ```

    Confirm that Node reports version 24. Record the absolute path printed by `command -v node`; Lab 4's systemd `ExecStart` must use this path. Do not install Node through NVM because its path may not be available to the systemd service.

    If DNF prints `Killed`, stop here; Node.js was not installed. Check memory and the kernel log:

    ```sh
    <copy>
    free -h
    sudo swapon --show
    sudo journalctl -k -b --no-pager | grep -Ei 'out of memory|oom|killed process' | tail -20
    </copy>
    ```

    If the kernel log confirms an out-of-memory event, verify the instance has the 2 OCPU and 12 GB shape specified in Task 1. If it does not, resize or recreate the instance to meet that minimum; extra swap is not a substitute for the required shape. If the instance already has the required shape and still reports an out-of-memory event, follow Oracle's [swap-file instructions](https://docs.oracle.com/en/operating-systems/oracle-linux/9/stordev/stordev-ImplementingSwapSpaces.html), then retry the install. If the log shows no out-of-memory event, check the instance shape and repository status before continuing.
## Task 3: Create Autonomous Database and Download the Wallet

1. From within your Oracle Cloud environment, you will create an instance of the Autonomous AI Database service.

    From the Cloud Dashboard, select the navigation menu icon in the upper left-hand corner, navigate to Oracle AI Database, and select Autonomous AI Database.
    ![Choose Oracle AI database, Autonomos AI Database](./images/lab-1-27-select-adb.png)

2. Click Create Autonomous AI Database.
    ![Create Autonomos Database](./images/lab-1-28-click-create-autonomous-database.png)

3. Enter or select these settings:

    - **Workload type:** Transaction Processing
    - **Always Free:** Turn on
    - **Database version:** 26ai
    - **ADMIN password:** Enter a strong password.

    ![Select the Transaction Processing workload for Autonomous AI Database](./images/lab-1-15-select-autonomous-db-workload.png)


    ![Select the Transaction Processing workload for Autonomous AI Database settings](./images/lab-1-15.1-select-autonomous-db-workload.png)

3. Open the database details page, select **Database connection**, and download the instance wallet. Set a strong wallet password. Keep the downloaded ZIP on your workstation until you transfer it over SSH.

    ![Open Database connection from the Autonomous AI Database details page](./images/lab-1-16-open-database-connection.png)

    ![Select the instance wallet and download the wallet credentials](./images/lab-1-17-download-instance-wallet.png)

4. From your workstation, create the bot directory on Compute and transfer the wallet. Replace the key filename and host address. Do not put the wallet password in a command.

    ```sh
    <copy>
    ssh -i ~/Downloads/<private-key-file> opc@<compute-public-ip> \
      'install -d -m 700 /home/opc/hackathon-bot'
    scp -i ~/Downloads/<private-key-file> \
      ~/Downloads/<database-wallet.zip> \
      opc@<compute-public-ip>:/home/opc/hackathon-bot/wallet.zip
    </copy>
    ```

5. On Compute, extract the wallet into a private directory and restrict access to the ZIP and extracted files to their owner. Save the wallet password in your password manager.

    ```sh
    <copy>
    chmod 600 /home/opc/hackathon-bot/wallet.zip
    install -d -m 700 /home/opc/hackathon-bot/wallet
    unzip -o /home/opc/hackathon-bot/wallet.zip \
      -d /home/opc/hackathon-bot/wallet
    chmod 700 /home/opc/hackathon-bot/wallet
    chmod 600 /home/opc/hackathon-bot/wallet/*
    </copy>
    ```

## Task 4: Configure HTTPS with Nginx and Certbot

1. In the OCI Console, open the Compute subnet security list or the instance NSG. Add these ingress rules:

    | Source type | Source CIDR | Protocol | Destination port | Purpose |
    | --- | --- | --- | --- | --- |
    | CIDR | `0.0.0.0/0` | TCP | `80` | Certbot HTTP validation and HTTP redirect |
    | CIDR | `0.0.0.0/0` | TCP | `443` | Public HTTPS for Discord |

    Allow SSH only from your workstation IP with `/32`. Keep port `3000` closed.

2. Connect to the Compute host over SSH and install Nginx:

    ```sh
    <copy>
    sudo dnf install -y nginx
    </copy>
    ```

3. Allow Nginx to connect to the local Node.js app through SELinux. Open the HTTP and HTTPS services in `firewalld`:

    ```sh
    <copy>
    sudo setsebool -P httpd_can_network_connect 1
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload
    sudo systemctl enable --now nginx
    </copy>
    ```

4. Create the Certbot webroot and an HTTP Nginx site. Replace `YOUR_PUBLIC_IP` with the reserved IPv4 address from Task 1.

    ```sh
    <copy>
    sudo mkdir -p /usr/share/nginx/html/.well-known/acme-challenge
    sudo chmod -R 755 /usr/share/nginx/html/.well-known
    sudo tee /etc/nginx/conf.d/hackathon-bot.conf >/dev/null <<'EOF'
    server {
        listen 80;
        server_name YOUR_PUBLIC_IP;

        location /.well-known/acme-challenge/ {
            root /usr/share/nginx/html;
        }

        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    EOF
    sudo nginx -t
    sudo systemctl reload nginx
    </copy>
    ```

    ![Configure the Nginx HTTP site and validate its configuration](./images/lab-1-18-nginx-http-configuration.png)

5. Test the HTTP challenge path. On Compute, create a test file and request it locally. From a computer outside OCI, request the same file by public IP. The response must not time out.

    ```sh
    <copy>
    sudo touch /usr/share/nginx/html/.well-known/acme-challenge/test
    curl -i http://127.0.0.1/.well-known/acme-challenge/test
    </copy>
    ```

    ![Receive HTTP 200 when testing the ACME challenge path locally](./images/lab-1-19-test-acme-path-locally.png)

    From your workstation, replace `YOUR_PUBLIC_IP` and request the public path:

    ```sh
    <copy>
    curl -i http://YOUR_PUBLIC_IP/.well-known/acme-challenge/test
    </copy>
    ```

    ![Receive HTTP 200 when testing the ACME challenge path through the public IP](./images/lab-1-20-test-acme-path-publicly.png)

6. Install Certbot 5.4 or newer from Snap. After the reboot, reconnect to Compute and wait for Snap initialization before installing Certbot.

    ```sh
    <copy>
    sudo dnf install -y oracle-epel-release-el9
    sudo dnf config-manager --set-enable ol9_developer_EPEL
    sudo dnf install -y snapd
    sudo systemctl enable --now snapd.socket
    sudo ln -sfn /var/lib/snapd/snap /snap
    sudo reboot
    </copy>
    ```

    ![Install Snap packages and reboot the Compute host](./images/lab-1-21-install-snapd-and-reboot.png)

    After reconnecting, run:

    ```sh
    <copy>
    sudo snap wait system seed.loaded
    sudo snap install --classic certbot
    sudo ln -sf /snap/bin/certbot /usr/local/bin/certbot
    sudo /snap/bin/certbot --version
    </copy>
    ```

    ![Install Certbot from Snap and confirm its version](./images/lab-1-22-install-certbot.png)

    Confirm the installed version is 5.4 or newer. Use `/snap/bin/certbot` with `sudo` so the command path is explicit.

7. First request a staging IP certificate. Replace `YOUR_PUBLIC_IP` with the reserved public address. At Certbot prompts, enter a contact email and accept the terms.

    ```sh
    <copy>
    sudo /snap/bin/certbot certonly --staging --preferred-profile shortlived --webroot --webroot-path /usr/share/nginx/html --cert-name ip-test --ip-address YOUR_PUBLIC_IP
    </copy>
    ```

    If the staging request succeeds, remove the test certificate:

    ```sh
    <copy>
    sudo /snap/bin/certbot delete --cert-name ip-test
    </copy>
    ```

    ![Request and remove the staging IP certificate](./images/lab-1-23-request-staging-ip-certificate.png)

8. Request the publicly trusted IP certificate:

    ```sh
    <copy>
    sudo /snap/bin/certbot certonly --preferred-profile shortlived --webroot --webroot-path /usr/share/nginx/html --ip-address YOUR_PUBLIC_IP
    sudo /snap/bin/certbot certificates
    </copy>
    ```

    Let’s Encrypt IP certificates expire after about six days. Certbot must renew them automatically. The certificate files are normally `/etc/letsencrypt/live/YOUR_PUBLIC_IP/fullchain.pem` and `/etc/letsencrypt/live/YOUR_PUBLIC_IP/privkey.pem`. Keep the private key off the workshop ZIP.

9. Replace the HTTP-only site with an HTTP redirect and HTTPS reverse proxy. Run this command as shown to create the configuration with `YOUR_PUBLIC_IP` placeholders:

    ```sh
    <copy>
    sudo tee /etc/nginx/conf.d/hackathon-bot.conf >/dev/null <<'EOF'
    server {
        listen 80;
        server_name YOUR_PUBLIC_IP;

        location /.well-known/acme-challenge/ {
            root /usr/share/nginx/html;
        }

        location / {
            return 301 https://$host$request_uri;
        }
    }

    server {
        listen 443 ssl;
        server_name YOUR_PUBLIC_IP;

        ssl_certificate /etc/letsencrypt/live/YOUR_PUBLIC_IP/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/YOUR_PUBLIC_IP/privkey.pem;
        ssl_protocols TLSv1.2 TLSv1.3;

        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    EOF
    </copy>
    ```

    Open the file in Nano:

    ```sh
    <copy>
    sudo nano /etc/nginx/conf.d/hackathon-bot.conf
    </copy>
    ```

    Press `Ctrl+\`, enter `YOUR_PUBLIC_IP`, and press **Enter**. Enter the reserved IPv4 address from Task 1, press **Enter**, then press `A` to replace every occurrence. Press `Ctrl+O`, **Enter** to save, then `Ctrl+X` to exit.

    Validate the edited configuration and reload Nginx:

    ```sh
    <copy>
    sudo nginx -t
    sudo systemctl reload nginx
    </copy>
    ```

    ![Validate the HTTPS Nginx configuration and reload Nginx](./images/lab-1-24-validate-nginx-config.png)

10. Add a deploy hook so Nginx reloads after Certbot renews the short-lived certificate. Then test renewal and confirm the Certbot timer is active.

    ```sh
    <copy>
    sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
    sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh >/dev/null <<'EOF'
    #!/bin/sh
    systemctl reload nginx
    EOF
    sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
    sudo /snap/bin/certbot renew --dry-run --no-random-sleep-on-renew
    sudo snap services certbot
    </copy>
    ```

    Certbot may add a randomized delay to non-interactive renewal runs. The option above skips that delay for this dry run; the enabled timer continues to handle scheduled renewals.

    ![Test Certbot renewal and confirm the renewal timer](./images/lab-1-25-test-certbot-renewal.png)

    The Discord interactions endpoint will be `https://YOUR_PUBLIC_IP/interactions`. Enter this URL in the Discord application settings in Lab 2. See [Let’s Encrypt IP certificate instructions](https://letsencrypt.org/2026/03/11/shorter-certs-certbot).

## Task 5: Check the Foundation

1. From the Compute host, confirm the expected Node.js version and the wallet files.

    ```sh
    <copy>
    node --version
    npm --version
    command -v node
    sudo systemctl is-active nginx
    sudo nginx -t
    test -r /home/opc/hackathon-bot/wallet/tnsnames.ora
    test -r /home/opc/hackathon-bot/wallet/ewallet.pem
    </copy>
    ```

    Confirm Node.js reports version 24, Nginx is active, and its configuration test succeeds. Record the path printed by `command -v node`; Lab 4's `ExecStart` must use it. The wallet file checks return silently when both files are readable.

    ![Verify Node.js, npm, Nginx, and wallet files on the Compute host](./images/lab-1-26-check-host-foundation.png)

2. From your workstation, replace `YOUR_PUBLIC_IP` and test HTTPS:

    ```sh
    <copy>
    curl -sS -o /dev/null -w 'HTTP %{http_code}; TLS verification %{ssl_verify_result}\n' https://YOUR_PUBLIC_IP/
    </copy>
    ```

    Before Lab 2 starts the bot, expect HTTP `502`: Nginx is responding, but its local bot service is not running yet. A TLS result of `0` confirms that certificate validation succeeded.

3. Continue to Lab 2. After the bot starts on port 3000, Nginx will proxy requests to it.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Ilan Gómez Guerrero, November 2026
