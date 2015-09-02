Contents  
***

   [[Preface|Photon-RPM-OSTree:-Preface]]  

1. [[Introduction|Photon RPM-OSTree: Introduction]]  
1.1 [[What is OSTree? How about RPM-OSTree?|Photon RPM-OSTree: Introduction#what-is-ostree-how-about-rpm-ostree]]  
1.2 [[Why use RPM-OSTree in Photon?|Photon RPM-OSTree: Introduction#why-use-rpm-ostree-in-photon]]  
1.3 [[Photon with RPM-OSTree installation profiles|Photon RPM-OSTree: Introduction#photon-with-rpm-ostree-installation-profiles]]  
1.4 [[Terminology|Photon RPM-OSTree: Introduction#terminology]]  
1.5 [[Sample code|Photon RPM-OSTree: Introduction#sample-code]]  
1.6 [[How to read this book|Photon-RPM-OSTree:-introduction#15-how-to-read-this-book]]
2. [[Installing a Photon RPM-OSTree host against default server repo|Photon-RPM-OSTree:-Installing-a-host-against-default-server-repo]]  
3. [[Concepts in action|Photon-RPM-OStree:-Concepts-in-action]]  
3.1 [[Querying the deployed filetrees|Photon-RPM-OStree:-Concepts-in-action#31-querying-the-deployed-filetrees]]  
3.2 [[Bootable filetree version|Photon-RPM-OStree:-Concepts-in-action#32-bootable-filetree-version]]  
3.3 [[Commit ID|Photon-RPM-OStree:-Concepts-in-action#33-commit-id]]  
3.4 [[OSname|Photon-RPM-OStree:-Concepts-in-action#34-osname]]  
3.5 [[Refspec|Photon-RPM-OStree:-Concepts-in-action#35-refspec]]  
3.6 [[Deployments|Photon-RPM-OStree:-Concepts-in-action#36-deployments]]
4. [[Host operations|Photon-RPM-OSTree:-Host-operations]]  
4.1 [[Upgrade|Photon-RPM-OSTree:-Host-operations#41-upgrade]]  
4.2 [[Rollback|Photon-RPM-OSTree:-Host-operations#42-rollback]]  
4.3 [[Deleting a deployed filetree|Photon-RPM-OSTree:-Host-operations#43-deleting-a-deployed-filetree]]  
4.4 [[File installation query|Photon-RPM-OSTree:-Host-operations#44-file-installation-query]]  
4.5 [[Package installation query|Photon-RPM-OSTree:-Host-operations#45-package-installation-query]]  
4.6 [[Switching to a different repo|Photon-RPM-OSTree:-Host-operations#46-switching-to-a-different-repo]]  
5. [[Installing a Photon RPM-OSTree server|Photon-RPM-OSTree:-Installing-a-server]]  
6. [[Installing a Photon RPM-OStree host against a custom server repo|Photon-RPM-OSTree:-Installing-a-host-against-a-custom-server-repo]]  
7. [[File oriented server operations|Photon-RPM-OStree:-File-oriented-server-operations]]  
7.1 [[Checking out a filetree|Photon-RPM-OStree:-File-oriented-server-operations#71-checking-out-a-filetree]]  
7.2 [[Committing changes to a filetree|Photon-RPM-OStree:-File-oriented-server-operations#72-committing-changes-to-a-filetree]]  
7.3 [[Downloading the changes at the host|Photon-RPM-OStree:-File-oriented-server-operations#73-downloading-the-changes-at-the-host]]  
8. [[Package oriented server operations|Photon-RPM-OSTree:-Package-oriented-server-operations]]  
8.1 [[JSON configuration file|Photon-RPM-OSTree:-Package-oriented-server-operations#71-json-configuration-file]]  
8.2 [[Package addition, removal, upgrade|Photon-RPM-OSTree:-Package-oriented-server-operations#72-package-addition-removal-upgrade]]  
8.3 [[RPMS repository|Photon-RPM-OSTree:-Package-oriented-server-operations#73-rpms-repository]]  
8.4 [[Composing a tree|Photon-RPM-OSTree:-Package-oriented-server-operations#74-composing-a-tree]]  
8.5 [[Automatic version prefix|Photon-RPM-OSTree:-Package-oriented-server-operations#75-automatic-version-prefix]]  
8.6 [[Starting a fresh repo|Photon-RPM-OSTree:-Package-oriented-server-operations#76-starting-a-fresh-repo]]   
9. [[Remotes|Photon RPM-OSTree:-Remotes]]   
9.1 [[Listing remotes|Photon-RPM-OSTree:-Remotes#81-listing-remotes]]  
9.2 [[Switching repositories|Photon-RPM-OSTree:-Remotes#81-switching-repositories]]  
9.3 [[Adding and removing remotes|Photon-RPM-OSTree:-Remotes#93-adding-and-removing-remotes]]
10. [[Running container applications between bootable images|Photon-RPM-OSTree:-Running-container-applications-bewteen-bootable-images]]

[[Appendix A: Common admin tasks|Photon-RPM-OSTree:-Appendix-A---Common-admin-tasks]]  
* [[How to enable ssh|Photon-RPM-OSTree:-Appendix-A---Common-admin-tasks#a1-how-to-enable-ssh]]
* [[How to change hostname|Photon-RPM-OSTree:-Appendix-A---Common-admin-tasks#how-to-change-hostname]]

***

About the author  
[Danut Moraru](mailto:dmoraru@vmware.com) is a Senior QA Engineer in the Photon OS Development team.  

[[Next page >|Photon-RPM-OSTree:-Preface]]