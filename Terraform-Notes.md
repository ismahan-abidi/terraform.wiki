
 **terraform ** : IAAC , l'infrastructure en tant que code (IaC)

Le cycle de vie de Terraform se compose de - init, plan, apply & destroy
 **terraform init** 
***

 Terraform init initialise le répertoire (.terraform) de travail qui comprend tous les fichiers de configuration 
 **terraform plan**
Cette commande permet de visualiser le plan d’exécution (les actions qui seront faites) sans les appliquer (mode Dry Run).
  **terraform apply**
Permet d’appliquer le plan d’exécution en créant, mettant à jour ou supprimant les éléments de l’infrastructure gérés.
  **terraform destroy**
Permet de supprimer les éléments d’infrastructure gérés par Terraform