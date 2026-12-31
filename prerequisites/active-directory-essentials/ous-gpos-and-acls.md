# OUs, GPOs and ACLs

## Setup&#x20;

```
CLIENT-02
	HR-PC
	Local Admin: Arjun
	Password: A@$$w0rd
	

CLIENT-01
	BLR-IT-LT01
	Local Admin: bahirji
	Password: B@$$w0rd

Server
	NEXUS-DC01
	Domain: robensive.local
	Administrator: P@$$w0rd	
	DSRM Password: D@M@$$w0rd
	

###########################################

Domain Users

1. moiz:"password@123" (BLR-IT-LT01 local admin)
2. rikunj:"Password@2026" (HR-PC local admin)
3. abhishek:"Password@1" 
4. Ujval:"Password@2"
```

## Organizational Unit (OU)

**Shortcut:** _`dsa.msc`_

As you can see from the [AD structure](active-directory-structure.md) section, an OU is simply a container that holds objects and nested OUs—nothing more than that.

<figure><img src="../../.gitbook/assets/image (2048).png" alt=""><figcaption></figcaption></figure>

**What we've created:**&#x20;

```
robensive.local
│
├── Departments [OU]
│   │
│   ├── Human Resources [Nested OU]
│   │   ├── Users [Nested OU]
│   │   │   └── rikunj
│   │   │
│   │   └── Workstations [Nested OU]
│   │       └── HR-PC
│   │
│   └── Information Technology [Nested OU]
│       ├── Users [Nested OU]
│       │   └── moiz
│       │
│       └── Workstations [Nested OU]
│           └── BLR-IT-LT01
│
├── Users [Default Container]
│   ├── abhishek
│   └── Ujval
│
└── Domain Controllers [Default OU]
    └── NEXUS-DC01
```

## Group Policy Objects (GPO)

**Shortcut:** _`gpmc.msc`_

A **Group Policy Object (GPO) is a collection of configuration settings used to centrally manage user and computer configurations in an Active Directory environment.**

<figure><img src="../../.gitbook/assets/image (2049).png" alt=""><figcaption><p>Things We Can Control Using GPOs (User and Computer Settings)</p></figcaption></figure>

### Steps to create a GPO&#x20;

1. **Linked the GPO:** Created `HR-Control Panel Restriction` and linked it directly to the **Human Resources (OU)**.
2. **Enabled Loopback Processing:** Under **Computer Configuration** > _Administrative Templates > System > Group Policy_, set **Configure user Group Policy loopback processing mode** to **Enabled** (**Merge**). \[so it will force this GPO's User settings onto anyone logging into these PCs.]
3. **Blocked Control Panel:** Under **User Configuration** > _Administrative Templates > Control Panel_, set **Prohibit access to Control Panel and PC settings** to **Enabled**.
4. **Result:** When any user logs into a PC in that OU, Loopback forces the computer's User policy to apply, blocking Control Panel only on those specific PCs.

### Result

Both the computers and the users have Control Panel blocked. The computers block any user account that tries to access Control Panel, and the user accounts are blocked from opening Control Panel on any PC.

{% tabs %}
{% tab title="User Blocked" %}
<figure><img src="../../.gitbook/assets/image (2052).png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Computer Blocked" %}
<figure><img src="../../.gitbook/assets/image (2053).png" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Access Control List (ACLs)&#x20;

An **Access Control List (ACL) is a list of permissions (ACE) associated with an object that determines which security principals can access or modify that object and what actions they can perform.**

### **ACL Components**&#x20;

<table><thead><tr><th width="122.20001220703125">Component</th><th>Meaning</th></tr></thead><tbody><tr><td>DACL</td><td>Defines who is allowed or denied access to an object.</td></tr><tr><td>ACE</td><td>An individual permission entry inside an ACL.</td></tr><tr><td>SACL</td><td>Defines which access activities should be audited.</td></tr></tbody></table>

An ACE generally contains:

* **Security Principal:** User or group receiving the permission.
* **Access Rights:** What actions are permitted or denied.
* **Access Type:** Allow or Deny.
* **Inheritance:** Whether permissions pass to child objects.

### Structure Of ACL&#x20;

```
Active Directory Object
│
└── Security Descriptor
    │
    ├── (Owner SID and Group SID)
    │
    ├── DACL (Discretionary Access Control List)
    │   │
    │   ├── ACE 1
    │   │   ├── Principal: User A
    │   │   ├── Access: Allow
    │   │   └── Permission: GenericRead
    │   │
    │   ├── ACE 2
    │   │   ├── Principal: User B
    │   │   ├── Access: Allow
    │   │   └── Permission: GenericWrite
    │   │
    │   └── ACE 3
    │       ├── Principal: Group A
    │       ├── Access: Allow
    │       └── Permission: WriteDACL
    │
    └── SACL (System Access Control List)
        └── Defines which access activities are audited
```

### Important ACL Permissions&#x20;

<table data-search="false"><thead><tr><th width="136.20001220703125">PowerShell / BloodHound Name</th><th>Windows GUI Name (ADUC Security Tab)</th><th>Windows ADSI / Protocol Constant &#x26; GUID</th><th>What It Allows</th></tr></thead><tbody><tr><td><strong><code>GenericAll</code></strong></td><td><strong>Full control</strong></td><td><code>ADS_RIGHT_GENERIC_ALL</code></td><td>Full control over the target object (read/write all properties, delete, change permissions/owner, and use all extended rights).</td></tr><tr><td><strong><code>GenericWrite</code></strong></td><td><strong>Write</strong> <em>(combination of Write all properties + Validated writes)</em></td><td><code>ADS_RIGHT_GENERIC_WRITE</code></td><td>Write to the object's properties and perform validated writes, without modifying its DACL or ownership.</td></tr><tr><td><strong><code>GenericRead</code></strong></td><td><strong>Read</strong> <em>(combination of Read all properties + Read permissions + List contents)</em></td><td><code>ADS_RIGHT_GENERIC_READ</code></td><td>Read the object's properties, permissions, and list its contents if it is a container.</td></tr><tr><td><strong><code>WriteDacl</code></strong></td><td><strong>Modify permissions</strong></td><td><code>ADS_RIGHT_WRITE_DAC</code></td><td>Modify the object's DACL (add, edit, or remove permission entries).</td></tr><tr><td><strong><code>WriteOwner</code></strong></td><td><strong>Modify owner</strong></td><td><code>ADS_RIGHT_WRITE_OWNER</code></td><td>Take ownership of the object (assigning yourself as the owner).</td></tr><tr><td><strong><code>WriteProperty</code></strong></td><td><strong>Write all properties</strong> <em>(or <code>Write &#x3C;Attribute></code> if scoped to one attribute)</em></td><td><code>ADS_RIGHT_DS_WRITE_PROP</code> <em>(plus optional Attribute <code>ObjectType</code> GUID)</em></td><td>Modify all properties or specific attributes (such as <code>member</code> or <code>servicePrincipalName</code>) of an object.</td></tr><tr><td><strong><code>AllExtendedRights</code></strong> <em><strong>(PowerShell:</strong><strong> </strong><strong><code>ExtendedRight</code></strong><strong> </strong><strong>with no GUID)</strong></em></td><td><strong>All extended rights</strong></td><td><code>ADS_RIGHT_DS_CONTROL_ACCESS</code> <em>(with <code>ObjectType</code> = All / <code>00000000-...</code>)</em></td><td>Exercise all applicable extended control-access rights on the object.</td></tr><tr><td><strong><code>ForceChangePassword</code></strong> <em><strong>(BloodHound edge; PowerShell:</strong><strong> </strong><strong><code>ExtendedRight</code></strong><strong>)</strong></em></td><td><strong>Reset password</strong></td><td><code>ADS_RIGHT_DS_CONTROL_ACCESS</code> + GUID <code>00299570-246d-11d0-a768-00aa006e0529</code> (<code>User-Force-Change-Password</code>)</td><td>Reset a user's password without knowing their existing password.</td></tr><tr><td><strong><code>CreateChild</code></strong></td><td><strong>Create all child objects</strong> <em>(or <code>Create &#x3C;ObjectType> objects</code>)</em></td><td><code>ADS_RIGHT_DS_CREATE_CHILD</code> <em>(plus optional Object Class GUID)</em></td><td>Create all or specified child objects inside a container or OU.</td></tr><tr><td><strong><code>DeleteChild</code></strong></td><td><strong>Delete all child objects</strong> <em>(or <code>Delete &#x3C;ObjectType> objects</code>)</em></td><td><code>ADS_RIGHT_DS_DELETE_CHILD</code> <em>(plus optional Object Class GUID)</em></td><td>Delete all or specified child objects from a container or OU.</td></tr></tbody></table>

### Steps

1. Open Active Directory Users and Computers.&#x20;
2. Right Click on `Human Resources` and select `Properties`.&#x20;
3. Select `Security` ⇒ `Advanced`.&#x20;
4. Add user along with required permissions.&#x20;



Thus, now the user **moiz** has been granted **GenericAll** rights over the **Human Resources** OU, which now allows **moiz** to **fully control all user, group, and computer objects within that OU—including resetting passwords, modifying group memberships, and altering permissions on those accounts.**

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

