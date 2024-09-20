## Prerequirements

- **Docker**  
- **make tool**  
- **setup `.env` file**

---



## Create SFTP servers

Run `Vagrantfile`:

```bash
vagrant up
```

---

## Deploy logs to other servers

Deploy ssh logs:

```bash
su sftp
cd scripts
./ssh-pub-key-exchange.sh
```

---


## Prepare `.env`

Create a file `.env`:

```bash
touch .env
```

---

## Run API and Web

Finally, to run the API and frontend, use:

```bash
docker-compose -f docker-compose.yaml up
```

---
