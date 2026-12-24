```sql
sheryar=# \d+ me

  field     | value
------------+---------------------------------------------------
  role      | full-stack engineer @ TechWinture · remote, Germany
  stack     | typescript · node · react · python · postgres · k8s
  building  | pathment.me
  teaching  | cloud & devops on youtube
  breaking  | postgres, on purpose, to see what happens
  on_call   | yes
(6 rows)
```

### Pathment

Open-source mentorship platform for companies. I built it solo, and now 18 contributors keep it going with me.
**3,000+ users · 500+ deploys · no Redis** (the email queue is just Postgres and `SKIP LOCKED`).

→ [pathment.me](https://pathment.me)

### Other things worth a look

- [**ticketing-microservices**](https://github.com/Sheryar-Ahmed/ticketing-microservices-web-app) · 6 services talking over NATS, deployed on Kubernetes
- [**mern-cicd-aws**](https://github.com/Sheryar-Ahmed/mern-cicd-aws) · push to main, it's live on AWS
- [**Observability, from scratch**](https://youtu.be/tWpm8iP1AHU) · OpenTelemetry, Prometheus, Grafana, Loki and Tempo wired into a real app
- [**Cloud & DevOps series**](https://youtube.com/playlist?list=PL_yEmchnldCPbxySt5lOA-aUvSAYDMQN4) · 8 AWS episodes for Dev Weekends

### Right now

```sql
SELECT topic FROM curiosity
WHERE status = 'in_progress'
FOR UPDATE SKIP LOCKED;
-- → MVCC, isolation levels, and a deadlock I caused myself
```

[portfolio](https://sheryarahmed.netlify.app) · [linkedin](https://linkedin.com/in/sheryar-ahmed) · [youtube](https://www.youtube.com/@sheryarsystems) · [email](mailto:royalsheryar505@gmail.com)
