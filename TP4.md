# Lab 4: Active Directory & FSMO Roles

Group: 21  
Names: Ethan Scherlippens, Léo Lelievre  
Domain: `entreprise.lab` (`WindowsServer`: `10.21.0.10` / `WindowsServer2`: `10.21.0.11`)  
Date: 30/11/2026

## 1. FSMO Scenarios & Observations

### Schema Master
- **Test:** Shut down `WindowsServer` (`10.21.0.10`), opened ADSI Edit (`adsiedit.msc`) on `WindowsServer2` (`10.21.0.11`), connected to the **Schema** context, and tried to create a new `attributeSchema`.
- **Result:** Fails immediately (server not operational / Schema Master unreachable). Only the Schema Master can modify the AD schema.

<img width="1038" height="718" alt="image" src="https://github.com/user-attachments/assets/ad2ae958-da7d-49b1-8dbe-660892cd30bf" />


### Domain Naming Master
- **Test:** Shut down `WindowsServer`, opened **Active Directory Domains and Trusts** (`domain.msc`) on `WindowsServer2`, and tried to add a new domain to `entreprise.lab`.
- **Result:** Fails with an error stating the Domain Naming Master cannot be contacted. No domains can be added or removed from the forest without this role.

<img width="1290" height="496" alt="image" src="https://github.com/user-attachments/assets/d9800a12-587d-4102-a532-a233d0723835" />

<img width="474" height="550" alt="image" src="https://github.com/user-attachments/assets/6f53d499-87c7-4a17-a0a3-958b3c5c0ea4" />



### RID Master
- **Test:** Shut down `WindowsServer`, opened **Active Directory Users and Computers** (`dsa.msc`) on `WindowsServer2`, and created 10 new users.
- **Result:** Works fine at first because `WindowsServer2` still has RIDs left in its pool (500 allocated). Once that pool runs out, user creation fails because no new RIDs can be allocated to generate unique SIDs.

<img width="939" height="536" alt="image" src="https://github.com/user-attachments/assets/75df9a5b-14a2-4390-bc44-a189c03b9bc6" />


### PDC Emulator
- **Test:** Shut down `WindowsServer`, changed a user's password on `WindowsServer2`, and checked replication with `repadmin /showrepl`.
- **Result:** The password changes locally on `WindowsServer2`, but replication fails (`RPC server unavailable`). Urgent password updates and domain NTP time sync stop working.

<img width="1289" height="724" alt="image" src="https://github.com/user-attachments/assets/939a81c0-2ec7-42a5-a169-b9d1ce3824f2" />


### Infrastructure Master
- **Test:** Shut down `WindowsServer`, moved a user between two domains in the forest, and checked the object references in `adsiedit.msc`.
- **Result:** Cross-domain group still point to the user's old Name because the Infrastructure Master isn't online to update cross-domain references.

### Failover (Transferring 2 Roles to `WindowsServer2`)
With both servers online, we transferred **RID Master** and **PDC Emulator** to `WindowsServer2`:

1. Checked current role owners:
   ```cmd
   netdom query fsmo
   ```
2. via `dsa.msc` -> right-click `entreprise.lab` -> **Change Domain Controller** -> **Operations Masters**.)*
3. Verified with `netdom query fsmo`: `PDCEmulator` and `RIDMaster` now point to `WindowsServer2`, while the other 3 roles remain on `WindowsServer`.

---

## 2. Questions

### 1. What are the impacts of each FSMO role crashing?
- **Schema Master:** No impact on users, but schema updates (like installing apps that extend AD) are blocked.
- **Domain Naming Master:** No impact on operations, but you can't add or remove domains in the forest.
- **RID Master:** No impact until existing DCs run out of their local 500-RID pool; after that, no new users, groups, or computers can be created.
- **PDC Emulator:** Immediate impact — urgent password replication stops, logins on other DCs can fail, GPO edits fail, and domain NTP time sync breaks.
- **Infrastructure Master:** No impact in a single-domain setup. In a multi-domain forest, moved or renamed objects keep outdated references in groups from other domains.

### 2. What strategies could you put in place to minimize these impacts in an organization?
- **Deploy at least two DCs:** Avoids a single point of failure and keeps AD authentication running if one server crashes.
- **Enable DNS on DCs:** Keeps name resolution working.
- **Monitor replication and DC health:** Regularly check `repadmin /replsummary` and server availability.
- **Schedule System State backups:** Allows restoring Active Directory if a domain controller is permanently lost.
- **Keep a recovery procedure:** Document how to transfer roles cleanly during maintenance vs. force-seize them in an emergency.

---

## 3. IT Procedure: Switching FSMO Roles Between Domain Controllers

1. **Check current role holders:**
   ```cmd
   netdom query fsmo
   ```
2. **Check replication health:**
   ```cmd
   repadmin /replsummary
   ```
3. **Case 1 — Normal transfer (both DCs online)** — run in PowerShell (Admin) on `WindowsServer2`:
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "WindowsServer2" -OperationMasterRole PDCEmulator,RIDMaster,InfrastructureMaster,SchemaMaster,DomainNamingMaster
   ```
   *(Only list the roles you actually want to move.)*
4. **Case 2 — Forced seizure (source DC permanently offline)** — add `-Force`:
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "WindowsServer2" -OperationMasterRole PDCEmulator,RIDMaster -Force
   ```
   don't reconnect the old server to the network after seizing its roles.)*
5. **Confirm the switch:**
   Run `netdom query fsmo` and `repadmin /replsummary` again to verify that the roles point to `WindowsServer2` and that there are no replication errors.