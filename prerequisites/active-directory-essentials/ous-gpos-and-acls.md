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
    ├── Owner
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

<table data-search="false"><thead><tr><th width="195.7999267578125">Permission</th><th>What it allows</th></tr></thead><tbody><tr><td><code>GenericAll</code></td><td>Full control over the target object.</td></tr><tr><td><code>GenericWrite</code></td><td>Write to the object's properties. Modification of properties not its DACL or ownership. </td></tr><tr><td><code>GenericRead</code></td><td>Read the object's properties and information.</td></tr><tr><td><code>WriteDACL</code></td><td>Modify the object's DACL (permission entries).</td></tr><tr><td><code>WriteOwner</code></td><td>Take ownership of the object.</td></tr><tr><td><code>WriteProperty</code></td><td>Modify specified properties of an object.</td></tr><tr><td><code>AllExtendedRights</code></td><td>Exercise all applicable extended control-access rights.</td></tr><tr><td><code>ForceChangePassword</code></td><td>Reset a user's password without knowing the existing password.</td></tr><tr><td><code>CreateChild</code></td><td>Create specified child objects inside a container.</td></tr><tr><td><code>DeleteChild</code></td><td>Delete specified child objects from a container.</td></tr></tbody></table>
