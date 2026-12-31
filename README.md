# Microsoft 365 Administration: SharePoint Security and Retention Governance

This project focused on building a Microsoft 365 administration lab centered on identity-driven access control and SharePoint governance. The work included creating users in Microsoft Entra ID using a bulk import method, organizing users by department using security groups, enforcing SharePoint access using role-based group assignments, and applying compliance controls through Microsoft Purview retention policies. The environment was validated using test user sign-ins to confirm least-privilege access and department isolation.

## Microsoft Entra ID User Provisioning

![Bulk import template](images/01-bulk-user-import.png)

User accounts were created in Microsoft Entra ID using a bulk creation workflow. A structured CSV template was used to import multiple users at once, enabling a realistic enterprise-style onboarding process. After import, users were placed into department-aligned security groups to support role-based access control across Microsoft 365 resources. This established a repeatable provisioning method that scales beyond manual user creation.

## Department Security Groups and RBAC Foundation

![Department security groups](images/02-security-groups.png)

Department security groups were created and used as the foundation for role-based access. Users were assigned to the appropriate department security groups so that access to SharePoint resources could be granted through group membership rather than individual permissions. This ensured the access model remained scalable, auditable, and aligned with least privilege.

## SharePoint Online Site and Permission Governance

![SharePoint sites](images/03-sharepoint-sites.png)

Multiple SharePoint sites were created to represent department workspaces and were organized under a hub structure.

![Access denied for a user outside the department](images/04-access-denied-test.png)

Site permissions were governed through security groups rather than broad or default access.

![Unique permissions on the Finance library](images/05-finance-library-permissions.png)

For sensitive areas such as Finance, permission inheritance was broken at the document library level to enforce unique permissions and prevent unintended access. Broad or default group access was replaced with explicit security group assignments, SG-FIN-Users and SG-FIN-Admins. All default members or visitor groups that could allow unintended access were removed.

## SharePoint Document Library Controls

Document governance was strengthened by enabling versioning within SharePoint libraries. In each department library, versioning was configured to retain major versions, storing up to 50 versions of a document. This ensures a history of document changes is maintained for audit and recovery purposes without requiring approval, and reduces the risk of accidental data loss.

## Microsoft Purview Retention Policy Configuration

A retention policy was created in Microsoft Purview using data lifecycle management. It was scoped only to SharePoint, with all other content locations (Exchange, OneDrive, Teams, etc.) turned off, and defined a seven-year retention period based on item creation date with automated deletion at the end of retention. This demonstrated compliance-aligned lifecycle management for regulated content, particularly for Finance-style data.

## Identity Governance Access Review

An access review was configured in Microsoft Entra ID Identity Governance to simulate periodic entitlement certification, scoped to the Finance security group (SG-FIN-Users). Justification and email notifications were enabled, and settings were applied so that non-responses would result in the removal of access. This demonstrated how organizations validate and recertify access over time rather than relying on one-time provisioning.

## Validation and Results

The final setup was validated using real test user logins. A Finance user (Slade) successfully accessed the Finance site and was blocked from the HR and IT sites, confirming department isolation and least privilege access. Governance controls were verified through versioning configuration, retention enforcement setup, and access review completion.

## General Configuration Notes

Although Microsoft 365 Groups were created for each department, they were not deeply governed or actively used as the primary permission control mechanism. Instead, the project focused on security groups for access enforcement. Microsoft 365 Groups remained private to avoid broad access, but they were not leveraged to assign permissions directly on content beyond membership. Teams and Exchange Online were not part of the final configuration scope, as the emphasis was placed on core governance and SharePoint administration.
