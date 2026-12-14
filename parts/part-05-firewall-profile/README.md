# Part 05: Enabling the Firewall and Adding a Firewall Profile

> [Back to all parts](../../README.md)

---

## Task

Enable the DSM firewall and create a custom firewall profile that only allows the required services.

---

## Step 1: Allow Management Services from the Lab Subnet Only

A rule was created with the source set to the IP range **172.26.202.1 – 172.26.202.255**:

![Source IP Range](screenshots/01-source-ip-range.png)

The built-in applications allowed by this rule are **File Station (5008, HTTPS)** and **Management UI (5001, DSM HTTPS)**:

![Built-in Applications](screenshots/02-built-in-applications.png)
![Application Rule](screenshots/03-application-rule.png)

## Step 2: Enable the Firewall and Select the Profile

The firewall and firewall notifications were enabled, and the custom profile was selected:

![Enable Firewall Profile](screenshots/04-enable-firewall-profile.png)

## Step 3: Allow a Custom Port

A custom rule allows **TCP port 6281**. This is the port used for Hyper Backup to a remote NAS in [Part 07](../part-07-hyper-backup/).

![Custom Port 6281](screenshots/05-custom-port-6281.png)

## Step 4: Final Rule Order

| Order | Ports | Protocol | Source IP | Action |
|---|---|---|---|---|
| 1 | File Station, Management UI | TCP | 172.26.202.1 – 172.26.202.255 | Allow |
| 2 | 6281 | TCP | All | Allow |
| 3 | All | All | All | **Deny** |

Rules at the top have higher priority. The final "deny all" rule blocks everything that is not explicitly allowed.

![Firewall Rules](screenshots/06-firewall-rules.png)
