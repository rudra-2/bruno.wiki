**Welcome to the Bruno, A postman alternative**

# Let's start with bruno
### 1) Download the bruno with this link
`https://www.usebruno.com/downloads`

Install and open bruno then you will see option to sign-up and login, sign-up by any account.
Adjust settings according your ease.

<br>

### 2) Import Tetrifox's workspace
<img width="987" height="312" alt="image" src="https://github.com/user-attachments/assets/6c264823-6e2e-462d-9edf-4281e29e57ae" />

**=> Click on My Workspace and select import workspace**
<br><br>
<br>

<img width="889" height="325" alt="image" src="https://github.com/user-attachments/assets/6476120c-a199-4aa4-911b-65859ed0af90" />


<br>

**=> Choose Git Repo. and paste this repo url to import our workspace**

`https://github.com/Tetrifox/Bruno-Api-Testing.git`

**=> Then it will asks for location to save that workspace. So, select a proper path.**

**=> Now Open our Workspace , you may see all collections**

<br>

### 3) Import Environment

<img width="816" height="493" alt="image" src="https://github.com/user-attachments/assets/0173eb93-7a2c-4a9e-aec2-b0ee2674e951" />

<br>

**=> Now, import or create environment. You can create/import for particular collection or globally**

**=> After you click on the import you have to upload a file which can be exported from postman**

<br>

<img width="647" height="618" alt="image" src="https://github.com/user-attachments/assets/e4cb3943-7398-41c9-877e-ef899fac8e1f" />

**=> At bottom, You can see the option for add .env file. So, Add all of your secrets here.**

### You are all set to test your first endpoint 🥳.

Before we move forward let's compare Bruno and Postman

<br>

### 4) Bruno vs Postman




<table class="tg"><thead>
  <tr>
    <th class="tg-0pky"></th>
    <th class="tg-0lax"><span style="font-weight:bold">Postman</span></th>
    <th class="tg-0lax"><span style="font-weight:bold">Bruno</span></th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-0lax">Data Storage</td>
    <td class="tg-0lax">Cloud</td>
    <td class="tg-0lax">Local + Git</td>
  </tr>
  <tr>
    <td class="tg-0lax">Open Source</td>
    <td class="tg-0lax">No</td>
    <td class="tg-0lax">Yes</td>
  </tr>
  <tr>
    <td class="tg-0lax">Collaboration</td>
    <td class="tg-0lax">Live Sync<br>Previously 3 members</td>
    <td class="tg-0lax">Git Operations<br>Unlimited members</td>
  </tr>
  <tr>
    <td class="tg-0lax">Performance</td>
    <td class="tg-0lax">Heavier</td>
    <td class="tg-0lax">Lightweight and Faster</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
</tbody></table>

<br>

### 5) Git Operations

=> Click **Ctrl + T** it will open Terminal.

=>Always pull latest updates before starting anything <br>
 **`git pull`**

=> Don't Forget to change branch for your assigned worked before you made any type of change <br>
**`git checkout -b fix/quote/var-null`**

=> Basic git commands <br>
 **`git add . `** <br>
 **`git commit -m "your message"`** <br>
 **`git push`** 

=> When there are some updates on main branch and you want that changes in your branch with your changes <br>
 **`git checkout main`** <br>
 **`git pull`** <br>
 **`git checkout your-branch`** <br>
 **`git rebase main`** <br>

=>Be careful with merge conflicts 🤧