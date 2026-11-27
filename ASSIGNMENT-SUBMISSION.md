# Cloud Deployment Assignment

Student: **Alaa Eddin Alsayed Alasa**  
GitHub: **AgileEMSE**  
Docker Hub: **agileemse**

## Deliverables

- Repository: https://github.com/AgileEMSE/cloud-deployments-assignment
- Docker image: https://hub.docker.com/r/agileemse/seminar-api
- Published Azure API: https://alaa-seminar-api-web-etaxbkbyc3cbf7c3.spaincentral-01.azurewebsites.net/api/message
- Azure service: App Service for Containers, Linux, Spain Central
- Image deployed: `agileemse/seminar-api:1.1`

## Verification

The public endpoint returns JSON containing the seminar message and image version. The image was tested locally with Docker and deployed publicly through Azure App Service.

The student subscription blocked Azure Container Apps environments through its region policy. App Service for Containers was used as the permitted Azure equivalent; it runs the same public Docker image and exposes the same port (`8080`).

## Database note

The API supports database-backed notes when `DB_URL` is provided. For this low-credit deployment, Azure was configured without a database, so the message and health endpoints remain public and the notes endpoints return `503 database not configured` rather than crashing the container.

## Reproduction

```bash
docker pull agileemse/seminar-api:1.1
docker run --rm -p 8080:8080 agileemse/seminar-api:1.1
curl http://localhost:8080/api/message
```
