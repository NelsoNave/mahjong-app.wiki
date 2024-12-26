<details>
  <summary>Next/React</summary>

  🔗 [Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling)

</details>

<details>
  <summary>Database</summary>
  
  ![Blank diagram](https://github.com/user-attachments/assets/1bc2c06b-360c-413c-915d-4e9053f2ebd3)

  ---

  🔗 [Lucidchart Link](https://lucid.app/lucidchart/c0f47628-d0d3-48a3-bccf-a4aec6b2f9b0/edit?invitationId=inv_1edce020-1b6b-4760-99c5-e1ff76c032c4&page=0_0#)

  🔗 [Spredsheet](https://docs.google.com/spreadsheets/d/1SCQ2Ftyk_pZaj1SQVzT-Eyk9Is7JIpAb1hnseZkG5V0/edit?gid=0#gid=0)

## How to Preview Swagger Documentation in VSCode
1. Install Swagger Viewer Extension
2. Open Command Palette(Press `Command + Shift + P`)
3. Run `Swagger Preview`
4. View the Documentation


</details>
<details>
  <summary>Test cases</summary>
 

  🔗 [Spredsheet](https://docs.google.com/spreadsheets/d/1vtdZzT3rG-imUVGPrB3x1vy3PfjPZ0xlGyIFTyi4AZw/edit?usp=sharing)

</details>

<details>
  <summary>Setup Supabase in local</summary>
 

## 1. add extensions
denoland.vscode-deno

## 2. install docker and supabase
execute following commands one by one.

```
# install deno
brew install deno
# install docker
brew install --cask docker

# install supabase
brew install supabase/tap/supabase
```

## 3. run supabase

```
supabase start
```

## 4. update prisma schema

```
npx prisma db push

npx prisma generate

# add seeds
npx prisma db seed
```

## 5. prisma studio

[prisma studio](http://127.0.0.1:54323)


</details>