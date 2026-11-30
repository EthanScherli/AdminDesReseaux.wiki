# Lab 4: Active Directory & FSMO Roles

**Group:** 21  
**Names:** Ethan Scherlippens, Léo Lelievre  
**Domain:** `entreprise.lab` (`WindowsServer`: `10.21.0.10` / `WindowsServer2`: `10.21.0.11`)  
**Date:** 30/11/2026
---

## 1. FSMO Scenarios & Observations

### Schema Master

* **Steps taken:**
  * Shut down `WindowsServer` (`10.21.0.10`), which holds the Schema Master role.
  * On `WindowsServer2` (`10.21.0.11`), opened ADSI Edit (`adsiedit.msc`), connected to the **Schema** naming context, and tried to create a new attribute (`attributeSchema`).
* **What is observed:**
  * Creation fails immediately with an error stating that the server is not operational or that the Schema Master cannot be contacted.
* **Why schema changes cannot be made:**
  * Only one domain controller in the entire forest is allowed to modify the Active Directory schema (the **Schema Master**). When it is turned off, the schema becomes read-only on `WindowsServer2` to prevent structural conflicts between servers.

---

### Domain Naming Master

* **Steps taken:**
  * Shut down `WindowsServer`, which holds the Domain Naming Master role.
  * On `WindowsServer2`, opened **Active Directory Domains and Trusts** (`domain.msc`) and tried to add a new domain to the `entreprise.lab` forest.
* **What is observed:**
  * The tool displays an error stating that the Domain Naming Master cannot be contacted, and adding the new domain fails.
* **Why the creation of the new domain fails:**
  * The **Domain Naming Master** is the only server authorized to add or remove domains in the forest to guarantee that each domain name remains unique. Without it, no changes can be made to the list of domains.

---

### RID Master

* **Steps taken:**
  * Shut down `WindowsServer`, which holds the RID Master role.
  * On `WindowsServer2`, opened **Active Directory Users and Computers** (`dsa.msc`) and created 10 new users.
* **What is observed:**
  * Creating the 10 users succeeds as long as `WindowsServer2` still has RIDs left in its local pool (500 RIDs allocated during promotion).
  * Once that local pool runs out, creation fails with an error stating that the directory service could not allocate a relative identifier (RID).
* **Why new users might fail to create:**
  * Every new security object (user, group, computer) must receive a unique SID based on a RID number. The **RID Master** distributes blocks of 500 RIDs to each domain controller to prevent duplicates. If `WindowsServer2` exhausts its block while the RID Master is offline, it can no longer create new accounts.

---

### PDC Emulator

* **Steps taken:**
  * Shut down `WindowsServer`, which holds the PDC Emulator role.
  * On `WindowsServer2`, changed a user's password and checked replication status with `repadmin /showrepl`.
* **What is observed:**
  * The password change is saved locally on `WindowsServer2`, but replication to `WindowsServer` fails (RPC server unavailable).
  * If a client tries to log in against another domain controller that has not received normal replication yet, authentication with the new password fails.
* **Why password changes might fail:**
  * The **PDC Emulator** receives urgent password updates first and acts as the reference when another domain controller receives an unrecognized password. When it is turned off, immediate password synchronization (as well as domain NTP time synchronization) is interrupted.

---

### Infrastructure Master

* **Steps taken:**
  * Shut down `WindowsServer`, which holds the Infrastructure Master role.
  * Moved a user between two different domains in the forest, then checked references to the moved object in **ADSI Edit** (`adsiedit.msc`).
* **What is observed:**
  * In the other domain (for example, inside a group's `member` attribute), the reference to the moved user still points to its old Distinguished Name (DN) and is not updated.
* **Why references to moved objects are not updated correctly:**
  * The **Infrastructure Master** is responsible for updating references to objects coming from another domain when they are moved or renamed. Because it is turned off, cross-domain links remain stuck with outdated information.

---

### Failover (Switching Two FSMO Roles to `WindowsServer2`)

To cleanly transfer two roles (for example, **RID Master** and **PDC Emulator**) from `WindowsServer` to `WindowsServer2` while both servers are online:

1. **Check current role holders** in Command Prompt (`cmd`) on `WindowsServer2`:
   ```cmd
   netdom query fsmo
   ```
2. **Transfer the roles via PowerShell** (run as Administrator on `WindowsServer2`):
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "WindowsServer2" -OperationMasterRole PDCEmulator,RIDMaster
   ```
   *(Using the GUI: open **Active Directory Users and Computers**, right-click `entreprise.lab` -> **Change Domain Controller...** and select `WindowsServer2`, then right-click `entreprise.lab` -> **Operations Masters...** and click **Change** under the **RID** and **PDC** tabs.)*
3. **Verify the failover** with `netdom query fsmo`: `PDCEmulator` and `RIDMaster` now point to `WindowsServer2`, while the other three roles remain on `WindwosServer`.

---

## 2. Questions

### 1. What are the impacts of each FSMO role crashing?

* **Schema Master:** No immediate impact on users, but it becomes impossible to modify the Active Directory schema (for example, when installing an application that extends the directory).
* **Domain Naming Master:** No immediate impact on daily operations, but it becomes impossible to add or remove a domain in the forest.
* **RID Master:** No impact as long as other domain controllers still have RIDs in their local pool. Once their pool is empty, no new users, groups, or computers can be created.
* **PDC Emulator:** Direct impact on production: loss of urgent password replication, possible login failures on other domain controllers, inability to edit GPOs, and loss of domain NTP time synchronization.
* **Infrastructure Master:** No impact in a single-domain environment. In a multi-domain forest, object moves or renames are no longer updated in groups located in other domains.

### 2. What strategies could you put in place to minimize these impacts in an organization?

* **Deploy at least two domain controllers:** Distribute load and keep a standby server ready to take over roles in case of hardware failure.
* **Enable DNS and Global Catalog (GC) on domain controllers:** Ensures continuous name resolution and avoids Infrastructure Master synchronization issues.
* **Monitor replication and server health:** Regularly check replication (`repadmin /replsummary`) and domain controller availability using a monitoring tool.
* **Perform regular backups:** Schedule regular **System State** backups of domain controllers to allow directory recovery.
* **Document a recovery procedure:** Maintain a clear procedure explaining how to cleanly transfer roles during planned maintenance and how to seize them (`Seize`) if a domain controller is permanently lost.

---

## 3. IT Procedure: Switching FSMO Roles Between Domain Controllers

1. **Identify which server currently holds the roles:**
   ```cmd
   netdom query fsmo
   ```
2. **Verify that replication between both domain controllers is healthy:**
   ```cmd
   repadmin /replsummary
   ```
3. **Case 1 — Normal transfer (both domain controllers are online):**
   Run in PowerShell (as Administrator) on the target domain controller (`WindowsServer2`):
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "WindowsServer2" -OperationMasterRole PDCEmulator,RIDMaster,InfrastructureMaster,SchemaMaster,DomainNamingMaster
   ```
   *(Only list the roles you want to move.)*
4. **Case 2 — Forced seizure (the original domain controller is permanently offline):**
   Add the `-Force` parameter to the command above:
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "WindowsServer2" -OperationMasterRole PDCEmulator,RIDMaster -Force
   ```
   *(Important: never power the old server back on in the network after seizing its roles.)*
5. **Verify the final result:**
   Run `netdom query fsmo` and `repadmin /replsummary` again to confirm that the roles now point to `WindowsServer2` and that no replication errors appear.