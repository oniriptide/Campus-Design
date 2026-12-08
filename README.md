hopefully I got this right. Please email me if it does not work. -Johan

Step 1:
- Use the following commands in a terminal to build the custom images in a ContainerLabs terminal or VSCode -
docker build -t custom-juiceshop:latest ./images/juiceshop
docker build -t custom-waf:latest ./images/modsec

Step 2:
- Deploy the design using this command -
sudo containerlab deploy -t lab.clab.yml

Step 3:
- Destroy the deployment using this command -
sudo containerlab destroy -t lab.clab.yml
