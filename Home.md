# Dojo Ionic 🐙
### Desarrollo de aplicaciones empresariales 👓
#### Universidad de Antioquia

Esta actividad está diseñada para ser realizada en un tiempo de 1 hora y 30 minutos.

### Objetivo
Generar aplicación para listar los repositorios públicos de un usuario de github.

### ¿Qué necesitamos?
1) [NodeJS](https://nodejs.org/es/) v6.x.x ó superios
2) npm v3.x.x
3) Apache cordova y ionic v3.x.x
```
npm instal -g cordova ionic
```
4) Editor de texto de su preferencia

### [Nuestro primer proyecto](https://ionicframework.com/getting-started/)

Para crear nuestro proyecto ejecutamos el comando
```
ionic start MyApp blank
```
Este comando inicia un proyecto con una plantilla vacía, para que comiences tu proyecto desde cero.

> Otras plantillas con las que puedes iniciar tu proyecto son:
> * tabs
> * sidemenu
> * aws
> * super
> * conference
> * tutorial
>
> Para ver la descripción de cada una ejecute el siguiente comando y seleccione la que mejor se acomode a su necesidad:
> ```
> ionic start MyApp
> ```

### Estructura del proyecto
Al ejecutar el comando anterior se generará un proyecto con una estructura similar a la siguiente.
```bash
MyApp
├── hook
├── node_modules
├── resources
├── www
├── src
│   ├── app
│   │   ├── app.component.ts
│   │   ├── app.html
│   │   ├── app.module.ts
│   │   ├── app.scss
│   │   └── main.ts
│   ├── assets
│   │   └── icon
│   │       └── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   ├── pages
│   │   └── home
│   │       ├── home.html
│   │       ├── home.scss
│   │       └── home.ts
│   ├── service-worker.js
│   └── theme
│       └── variables.scss
├── config.cml
├── ionic.config.json
├── package-lock.json
├── tsconfig.json
└── tslint.json
```

### API GitHub
##### [Documentación oficial](https://developer.github.com/v3/)
Link: https://api.github.com

Para comenzar con nuestra aplicación es necesario entender y analizar la API de Github, la cual vamos a consumir para visualizar la información de un usuario determinado.

#### Ver información de un usuario
Para ver la información de un usuario solo en necesario realizar la siguiente petición get:

```
GET /users/:username
```

Respuesta
```JSON
{
  "login": "octocat",
  "id": 583231,
  "avatar_url": "https://avatars3.githubusercontent.com/u/583231?v=4",
  "gravatar_id": "",
  "url": "https://api.github.com/users/octocat",
  "html_url": "https://github.com/octocat",
  "followers_url": "https://api.github.com/users/octocat/followers",
  "following_url": "https://api.github.com/users/octocat/following{/other_user}",
  "gists_url": "https://api.github.com/users/octocat/gists{/gist_id}",
  "starred_url": "https://api.github.com/users/octocat/starred{/owner}{/repo}",
  "subscriptions_url": "https://api.github.com/users/octocat/subscriptions",
  "organizations_url": "https://api.github.com/users/octocat/orgs",
  "repos_url": "https://api.github.com/users/octocat/repos",
  "events_url": "https://api.github.com/users/octocat/events{/privacy}",
  "received_events_url": "https://api.github.com/users/octocat/received_events",
  "type": "User",
  "site_admin": false,
  "name": "The Octocat",
  "company": "GitHub",
  "blog": "http://www.github.com/blog",
  "location": "San Francisco",
  "email": null,
  "hireable": null,
  "bio": null,
  "public_repos": 7,
  "public_gists": 8,
  "followers": 1876,
  "following": 5,
  "created_at": "2011-01-25T18:44:36Z",
  "updated_at": "2017-08-23T04:12:08Z"
}
```

#### Listar repositorios de un usuario
Para listar todos los repositorios de un usuario determinado es necesario realizar la siguiente petición:

```
GET /users/:username/repos
```
Respuesta
```JSON
[
  {
    "id": 1296269,
    "owner": {
      "login": "octocat",
      "id": 1,
      "avatar_url": "https://github.com/images/error/octocat_happy.gif",
      "gravatar_id": "",
      "url": "https://api.github.com/users/octocat",
      "html_url": "https://github.com/octocat",
      "followers_url": "https://api.github.com/users/octocat/followers",
      "following_url": "https://api.github.com/users/octocat/following{/other_user}",
      "gists_url": "https://api.github.com/users/octocat/gists{/gist_id}",
      "starred_url": "https://api.github.com/users/octocat/starred{/owner}{/repo}",
      "subscriptions_url": "https://api.github.com/users/octocat/subscriptions",
      "organizations_url": "https://api.github.com/users/octocat/orgs",
      "repos_url": "https://api.github.com/users/octocat/repos",
      "events_url": "https://api.github.com/users/octocat/events{/privacy}",
      "received_events_url": "https://api.github.com/users/octocat/received_events",
      "type": "User",
      "site_admin": false
    },
    "name": "Hello-World",
    "full_name": "octocat/Hello-World",
    "description": "This your first repo!",
    "private": false,
    "fork": false,
    "url": "https://api.github.com/repos/octocat/Hello-World",
    "html_url": "https://github.com/octocat/Hello-World",
    "archive_url": "http://api.github.com/repos/octocat/Hello-World/{archive_format}{/ref}",
    "assignees_url": "http://api.github.com/repos/octocat/Hello-World/assignees{/user}",
    "blobs_url": "http://api.github.com/repos/octocat/Hello-World/git/blobs{/sha}",
    "branches_url": "http://api.github.com/repos/octocat/Hello-World/branches{/branch}",
    "clone_url": "https://github.com/octocat/Hello-World.git",
    "collaborators_url": "http://api.github.com/repos/octocat/Hello-World/collaborators{/collaborator}",
    "comments_url": "http://api.github.com/repos/octocat/Hello-World/comments{/number}",
    "commits_url": "http://api.github.com/repos/octocat/Hello-World/commits{/sha}",
    "compare_url": "http://api.github.com/repos/octocat/Hello-World/compare/{base}...{head}",
    "contents_url": "http://api.github.com/repos/octocat/Hello-World/contents/{+path}",
    "contributors_url": "http://api.github.com/repos/octocat/Hello-World/contributors",
    "deployments_url": "http://api.github.com/repos/octocat/Hello-World/deployments",
    "downloads_url": "http://api.github.com/repos/octocat/Hello-World/downloads",
    "events_url": "http://api.github.com/repos/octocat/Hello-World/events",
    "forks_url": "http://api.github.com/repos/octocat/Hello-World/forks",
    "git_commits_url": "http://api.github.com/repos/octocat/Hello-World/git/commits{/sha}",
    "git_refs_url": "http://api.github.com/repos/octocat/Hello-World/git/refs{/sha}",
    "git_tags_url": "http://api.github.com/repos/octocat/Hello-World/git/tags{/sha}",
    "git_url": "git:github.com/octocat/Hello-World.git",
    "hooks_url": "http://api.github.com/repos/octocat/Hello-World/hooks",
    "issue_comment_url": "http://api.github.com/repos/octocat/Hello-World/issues/comments{/number}",
    "issue_events_url": "http://api.github.com/repos/octocat/Hello-World/issues/events{/number}",
    "issues_url": "http://api.github.com/repos/octocat/Hello-World/issues{/number}",
    "keys_url": "http://api.github.com/repos/octocat/Hello-World/keys{/key_id}",
    "labels_url": "http://api.github.com/repos/octocat/Hello-World/labels{/name}",
    "languages_url": "http://api.github.com/repos/octocat/Hello-World/languages",
    "merges_url": "http://api.github.com/repos/octocat/Hello-World/merges",
    "milestones_url": "http://api.github.com/repos/octocat/Hello-World/milestones{/number}",
    "mirror_url": "git:git.example.com/octocat/Hello-World",
    "notifications_url": "http://api.github.com/repos/octocat/Hello-World/notifications{?since, all, participating}",
    "pulls_url": "http://api.github.com/repos/octocat/Hello-World/pulls{/number}",
    "releases_url": "http://api.github.com/repos/octocat/Hello-World/releases{/id}",
    "ssh_url": "git@github.com:octocat/Hello-World.git",
    "stargazers_url": "http://api.github.com/repos/octocat/Hello-World/stargazers",
    "statuses_url": "http://api.github.com/repos/octocat/Hello-World/statuses/{sha}",
    "subscribers_url": "http://api.github.com/repos/octocat/Hello-World/subscribers",
    "subscription_url": "http://api.github.com/repos/octocat/Hello-World/subscription",
    "svn_url": "https://svn.github.com/octocat/Hello-World",
    "tags_url": "http://api.github.com/repos/octocat/Hello-World/tags",
    "teams_url": "http://api.github.com/repos/octocat/Hello-World/teams",
    "trees_url": "http://api.github.com/repos/octocat/Hello-World/git/trees{/sha}",
    "homepage": "https://github.com",
    "language": null,
    "forks_count": 9,
    "stargazers_count": 80,
    "watchers_count": 80,
    "size": 108,
    "default_branch": "master",
    "open_issues_count": 0,
    "topics": [
      "octocat",
      "atom",
      "electron",
      "API"
    ],
    "has_issues": true,
    "has_wiki": true,
    "has_pages": false,
    "has_downloads": true,
    "pushed_at": "2011-01-26T19:06:43Z",
    "created_at": "2011-01-26T19:01:12Z",
    "updated_at": "2011-01-26T19:14:43Z",
    "permissions": {
      "admin": false,
      "push": false,
      "pull": true
    },
    "allow_rebase_merge": true,
    "allow_squash_merge": true,
    "allow_merge_commit": true,
    "subscribers_count": 42,
    "network_count": 0
  }
]
```

### Implementación de la API
Los providers permiten realizar conexión con API's y creación de servicios de forma rápida.

Se pueden crear un providers de dos formas: Manual y Automática. Para esta última corra en la carpoeta del proyecto el siguiente comando.

```bash
ionic generate provider Github
[OK] Generated a provider named Github!
```
o
```bash
$  ionic g provider Github
[OK] Generated a provider named Github!
```

Esto generará la siguiente una carpeta en el directorio src

```bash
providers
└── github
    └── github.ts
```
> Debemos verificar que el provider quede registrado en el app.module.ts para poder acceder a el desde la aplicación.

```typescript
.
.
import { GitHubServiceProvider } from '../providers/git-hub-service/git-hub-service';
import { HttpModule } from '@angular/http';

@NgModule({
  .
  .
  imports: [
    BrowserModule,
    IonicModule.forRoot(MyApp),
    HttpModule
  ],
  .
  .
  providers: [
    StatusBar,
    SplashScreen,
    {provide: ErrorHandler, useClass: IonicErrorHandler},
    GitHubServiceProvider
  ]
})
export class AppModule {}
```

En el archivo github.ts copiaremos el siguiente código para consumir la API de Github, ya que para efectos del ejercicio no es necesario profundizar en el tema.

```typescript
import { Injectable } from '@angular/core';
import { Http } from '@angular/http';
import 'rxjs/add/operator/map';

@Injectable()
export class GitHubProvider {

    apiLink:any = "https://api.github.com/users/"

    constructor(public http: Http) {}

    buscarUsuario(usuario:string){
        return new Promise((resolve, reject)=> {
          var link:string = this.apiLink + usuario
          this.http.get(link).map(res=>res.json()).subscribe(
            (data) => {
              resolve(data)
            },
            (error) => {
              reject("Error: "+ error)
            })
    })}

    cargarRepos(usuario:string){
      return new Promise((resolve, reject)=> {
        var link:string = this.apiLink + usuario + "/repos"
        this.http.get(link).map(res=>res.json()).subscribe(
          (data) => {
            resolve(data)
          },
          (error) => {
              reject("Error: "+ error)
          })
    })}
}
```

 > Para mayor información de como consumir API en Ionic te recomendamos leer el siguiente [blog.](http://blog.ionic.io/10-minutes-with-ionic-2-calling-an-api/)

Como podemos observar se tienen dos métodos los cuales reciben como parámetro un string, el cual contiene los el nombre del usuario del cual queremos obtener información y retornan una promesa donde si la respuesta es exitosa retornará un JSON con la respuesta de la API.

### Pages
Al crear el proyecto Ionic nos genera automáticamente la página Home, ésta es la que se muestra cuando corremos el proyecto. Contiene la siguiente estructura:

```bash
pages
└── home
    ├── home.html
    ├── home.scss
    └── home.ts
```

- En el archivo home.html incluimos todo el diseño de las vistas, y los componentes que ionic nos ofrece.
- En home.scss podemos agregar estilos especializados.
- Por último en el home.ts se agrega toda la lógica de la vista.

Para generar una nueva página, al igual que los providers, puedes generarlos de forma manual o automática. Para esta última solo es necesario ejecutar el siguiente comando:

```bash
$ ionic generate page Repositorios
[OK] Generated a page named Repositorios!
```
o 

```bash
$ ionic g page Repositorios
[OK] Generated a page named Repositorios!
```
> No olvides verificar que ésta haya sido añadida en el app.module.ts en declarations y entryComponents.

#### Lógica
Nuestro primer objetivo es acceder al servicio y llamar el método para buscar la información de un usuario. 

Para ello necesitamos inyectar el provider en la vista.

```typescript
import { GithubProvider } from "../../providers/github/github";
.
.
constructor(private _github: GitHubServiceProvider) {
    }
```

Para acceder a los métodos del provider solo es necesario llamar y mandar el parámetro solicitado. Ya que retorna una promera, es necesario acceder a la respuesta por medio de los métodos then y catch. 

```typescript
    this._github.buscarUsuario(this.username)
        .then((response) => {
        }).catch( (err) => {
        })
```

En caso de que la petición sea exitosa la respuesta será entregada en la variable response.

#### Diseño
Aquí tienes la libertad de explotar tu imaginación y diseñar la vista como prefieras. A continuación te listamos algunos de los componentes que ofrece ionic y su uso.

##### Interpolación (Angular)
La interpolación, nos facilita acceder a los datos que se tienen en el archivo .ts desde el html, solo en necesario escribir el nombre de la variable entre doble llave. Ejemplo: {{variable}}.

##### Ion-Title
El título es el nombre que aparecerá en la barra superior de la aplicación.
```html
<ion-title>Dojo Ionic</ion-title>
```

##### Ion-content
Aquí se debe ponen todos los componentes a utilizar en la aplicación, como botones, iconos, inputs, cards, entre otros.
```html
<ion-content padding>....</ion-content>
```
##### Ion-Item
Allí puedes agrupar varios elementos para conformar un componente completo, como un input con su descripción.
```html
<ion-item>
    <ion-label fixed>Username</ion-label>
    <ion-input type="text" value=""></ion-input>
  </ion-item>
```
### Botones
También podemos agregar botones con estilos y asociarlos una fusiones para cuando se les de click.

```html
<button ion-button color="secondary" (click)="saludar()">Hola Mundo</button>
```

Para ver más componentes dirígete a la [documentación de Ionic.](http://ionicframework.com/docs/components)

### Reto
Ya sabemos como acceder a la API y como diseñar las vistas, ahora solo debemos mostrar la información desde una vista.

El reto es agregar un campos de texto donde podamos ingresar el nombre del usuario, y al presionar un botón, nos muestre en una Card el nombre, la imagen, la descripción y el número de repositorios del usuario.