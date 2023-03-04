## URLs
Conda-Forge feedstock: https://github.com/conda-forge/unicorn-binance-websocket-api-feedstock

## Create and distribute releases
### Prerequisite
- Linux with Python > 3.7

### Packageing
1. Update Version in Changelog, Sphinx `config.py` and Manager
2. [Create docs](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-suite/wiki/How-to-create-docs%3F)
3. ./pypi/create_wheel.sh
4. ./pypi/upload_wheel.sh
5. Create Github Release and upload files 
6. Edit discussion title (add version)
7. Open Feedstock repo, fork it, increase version and hash in recipe, PR, wait
