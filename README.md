
# Option 4: Automated Infrastructure Validation

This project uses Terraform and Docker to set up a small testing environment. Terraform creates a custom Docker network and deploys two containers: an Nginx web server (`web`) and an Alpine Linux container (`test-client`).

The test client is used to make a request to the web server to check that everything is working correctly. The `test.sh` script runs from the host machine and uses `docker exec` to perform the test inside the Alpine container. If the web server returns the expected response, the test passes. Otherwise, the script returns a nonzero exit code.

**Real-world application:** This is similar to automated smoke testing used in CI/CD pipelines. After infrastructure is deployed, automated tests can check that services are running and communicating properly before an application is released.

## Deploy

Run these commands to initialize Terraform, check the configuration, preview the changes, and deploy the containers.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

## Test

Once everything is deployed, use the following commands to check that the containers and network are working as expected.

```bash
docker ps
docker network inspect app-network
docker exec test-client wget -qO- http://web
./test.sh; echo "exit code: $?"
terraform plan   # Should show: No changes
```

The test should successfully retrieve the Nginx response. The exit code should be `0` if everything works correctly. Running `terraform plan` again should show that there are no additional changes needed.

## Destroy

When finished, run the following command to remove the containers and other resources created by Terraform.

```bash
terraform destroy
```

