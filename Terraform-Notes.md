**terraform**  : IAAC , l'infrastructure en tant que code (IaC)<br/>

Le cycle de vie de Terraform se compose de - init, plan, apply & destroy<br/>
 **terraform init** <br/>
 Terraform init initialise le répertoire (.terraform) de travail qui comprend tous les fichiers de configuration 
 **terraform plan** <br/>
Cette commande permet de visualiser le plan d’exécution (les actions qui seront faites) sans les appliquer (mode Dry Run).
  **terraform apply** <br/>
Permet d’appliquer le plan d’exécution en créant, mettant à jour ou supprimant les éléments de l’infrastructure gérés.
  **terraform destroy** <br/>
Permet de supprimer les éléments d’infrastructure gérés par Terraform <br/>
-le fichier terraform.tfstate:
