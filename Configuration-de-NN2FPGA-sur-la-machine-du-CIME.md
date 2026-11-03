Emplacement de la lib: /calcul/nn2FPGA
Script: ./run.sh

Modifications des scripts run.sh et docker/xilinx_entrypoint.sh pour adapter  les chemins et le sourcing des configurations à la machine. 
L’installation Vivado et Vitis 2024.2 se trouvent dans /softslin/vivado_24.2. 
Fichier de settings à sourcer dans ~/settings/settings_vivado_2024.2.sh repris pour la modif des scripts.

Dans run.sh:
modification des chemins (XILINX_DIR=”/softslin/vivado_24.2” pour l’emplacement des outils, NN2FPGA_ROOT_DIR=”${WORKSPACE_ROOT_DIR}/nn2FPGA pour trouver correctement les dépendances internes, évidemment cela dépend du nom du dossier où NN2FPGA a été installé, dans notre cas à cause des minuscules il fallait changer le chemin inscrit en dur).”

Dans xilinx_entrypoint.sh: 
modification du sourçage: cette partie du script a été remplacée par le script ~/settings/settings_vivado_2024.2.sh pour récupérer correctement les outils

Après ceci le script fonctionne et la compilation LLVM passe.