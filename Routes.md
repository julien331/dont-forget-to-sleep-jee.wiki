| Route | Contrôleur | Page| Méthode | Remarques |
| ------ | --------- | --------- | --------- | --------- |
| / | HomeController | index.html | GET | Page de la liste des tâches |
| /login | Securite page de login |  | GET et POST |  |
| /signup| UserController | signup.html | GET et POST| |
| autres routes de comptes | UserController | | GET et POST | oubli de mots de passe, etc... |
| /tasks | TaskController | JSON | GET | liste des tâches en JSON |
| /task/{id} | TaskController | task.html | GET | Consultation |
| /task/edit/{id} | TaskController |  | POST | Mise à jour |
| /task/edit/{id}/done | TaskController |  |  | Marquer tâche comme terminée |
| /task/delete/{id} | TaskController |  | GET | Suppression |
| /task | TaskController |  | GET et POST | Création (GET pour affichage du formulaire) |

