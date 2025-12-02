# ansible-playground

## Notes

- Specify nodes in inventory file
- Make sure to add public ssh key to os-login for the personal account `gcloud compute os-login ssh-keys add --key-file ~/.ssh/node-access.pub`
- make sure its listed: `gcloud compute os-login ssh-keys list` and is one time operation, if using same cloud account