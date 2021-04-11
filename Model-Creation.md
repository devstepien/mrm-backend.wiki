## Model Creation

The models are being created with `sequelize` assistant through migrations: 


- Address:

```bash
npx sequelize-cli model:create --name Address --attributes street:string,cep:string,city:string,number:string
```

- Customer:

```bash
npx sequelize-cli model:create --name Customer --attributes company_name:string,cnpj:string,cpf:string,phone_number:string,email:string
```


## Running migration

To have the DB in the right state, we need to run all the migrations in the right order:

```bash
npx sequelize-cli db:migrate
```