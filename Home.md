## Welcome to the VpK wiki!

Version 5.0.1 significantly improved the features available on the Cluster tab.  Prior to 5.0.1 there was only the ability to list all  resources in the cluster, shown in a table view.  Now, with 5.0.1 a new 3D view of the cluster has been added.  

The primary view of the 3d cluster is shown as a circle with each node as a portion of the circle, think of a slice of pie.  Each node displays the pods with multiple colors representing different status, e.g. running, completed, failed, etc.  Above the pods are shown defined services with connection lines.  Below the pods are persistent volume claims, persistent volumes, and storage classes, all with connecting lines.  Clicking on any displayed resource item will result in the name and brief description shown above the view.  In the description area click the icon to view the resource definition details.   

The 3d view can be filtered to only show the desired data.  Filtering can be done by namespace, nodes, pod type, network, and storage storage.

Hope this new view of the cluster aids in understanding what's inside of kubernetes. 

