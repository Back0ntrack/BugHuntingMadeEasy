# Active Directory Structure

Active Directory ⇒ A directory service that represents network resources and infrastructure components as objects with attributes, organizes them into a hierarchical structure, and enables centralized management, authentication, and authorization.

## AD Components (Top-Down Approach)

<figure><img src="../../.gitbook/assets/image (2047).png" alt=""><figcaption></figcaption></figure>

* **Forest (Security Boundary):** _A Forest is the top-level structure in Active Directory that contains one or more domain trees. All domains within a forest share a common schema, configuration, and Global Catalog, and have automatic trust relationships. A forest acts as the security boundary of Active Directory._&#x20;
* **Domain (Administrative Boundary):** _A Domain is a logical container in Active Directory that groups users, computers, and other resources under a common administrative boundary._&#x20;
* **Domain Controller (DC):** _Servers running Active Directory Domain Services (AD DS) that store directory data and handle authentication and authorization requests._&#x20;
* **Organizational Unit (Logical Container):** _An Organizational Unit (OU) is a logical container within an Active Directory domain used to organize users, computers, and other objects. It allows administrators to delegate administrative permissions and apply Group Policy settings to specific objects._

{% hint style="info" %}
_An OU can contain one or more child OUs._&#x20;
{% endhint %}

* **Objects:** _Objects are individual entities stored in Active Directory, such as users, computers, groups, and OUs, each representing a resource within the directory._
* **Attributes:** _Attributes are properties of an object that store information about it, such as a user's name, email address, username, or group membership._



