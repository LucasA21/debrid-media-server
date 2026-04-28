# Funcion normal

cine() {
C_CYAN='\033[0;36m'; C_PURP='\033[0;35m'; C_GREEN='\033[0;32m'; C_RED='\033[0;31m'; C_BOLD='\033[1m'; NC='\033[0m'

    echo -e "\n${C_CYAN}${C_BOLD}🎬 SERVICIOS (Modo Simple)${NC}"
    echo -e "${C_CYAN}1)${NC} Plex  ${C_CYAN}2)${NC} Jellyfin ${C_CYAN}3)${NC} Ambos"
    echo -ne "${C_BOLD}Selección: ${NC}"; read OPCION

    case $OPCION in
        1) SERVER="plex" ;; 2) SERVER="jellyfin" ;; 3) SERVER="plex jellyfin" ;;
        *) echo -e "${C_RED}Error: Opción inválida.${NC}"; return 1 ;;
    esac

    START_TIME=$SECONDS
    echo -e "\n${C_PURP}Iniciando infraestructura base...${NC}"

    # Solo levantamos lo esencial
    docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d zurg cli_debrid $SERVER > /dev/null 2>&1

    echo -ne "${C_PURP}Sincronizando Zurg... ${NC}"
    while ! nc -z localhost 9999 > /dev/null 2>&1; do echo -ne "."; sleep 1; done
    echo -e " ${C_GREEN}OK${NC}"

    echo -ne "${C_PURP}Montando unidad rclone... ${NC}"
    sudo systemctl start rclone-zurg && echo -e "${C_GREEN}OK${NC}"

    ELAPSED=$(( SECONDS - START_TIME ))
    echo -e "\n${C_GREEN}${C_BOLD}✅ SISTEMA LISTO (${ELAPSED}s)${NC}"

    echo -ne "Plex:       " && echo -e "http://app.plex.tv/desktop"
    echo -ne "cli_debrid: " && echo -e "http://localhost:5000"
    echo -e ""

}

# Funcion solo con bazzar y sonarr

cine() {
echo -e "\n${C_CYAN}${C_BOLD}🎬 SERVICIOS${NC}"
    echo -e "${C_CYAN}1)${NC} Plex  ${C_CYAN}2)${NC} Jellyfin ${C_CYAN}3)${NC} Ambos"
echo -ne "${C_BOLD}Selección: ${NC}"
read OPCION

    case $OPCION in
        1) SERVER="plex" ;;
        2) SERVER="jellyfin" ;;
        3) SERVER="plex jellyfin" ;;
        *) echo -e "${C_RED}Error: Opción inválida.${NC}"; return 1 ;;
    esac

    # Preguntas para la suite de automatización
    echo -ne "\n${C_PURP}¿Habilitar gestión de SERIES (Sonarr + Bazarr)? [s/n]: ${NC}"
    read ACT_SONARR
    echo -ne "${C_PURP}¿Habilitar gestión de PELÍCULAS (Radarr)? [s/n]: ${NC}"
    read ACT_RADARR

    START_TIME=$SECONDS
    echo -e "\n${C_PURP}Iniciando infraestructura...${NC}"

    # Usamos comandos directos para evitar errores de variables en Docker
    if [[ "$ACT_SONARR" == "s" && "$ACT_RADARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d zurg cli_debrid sonarr bazarr radarr > /dev/null 2>&1
    elif [[ "$ACT_SONARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d zurg cli_debrid sonarr bazarr > /dev/null 2>&1
    elif [[ "$ACT_RADARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d zurg cli_debrid radarr > /dev/null 2>&1
    else
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d zurg cli_debrid > /dev/null 2>&1
    fi

    sleep 1

    if [[ "$OPCION" == "3" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d plex > /dev/null 2>&1
        sleep 2
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d jellyfin > /dev/null 2>&1
    else
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $SERVER > /dev/null 2>&1
    fi

    echo -ne "${C_PURP}Sincronizando Zurg... ${NC}"
    while ! nc -z localhost 9999 > /dev/null 2>&1; do
        echo -ne "."
        sleep 1
    done
    echo -e " ${C_GREEN}OK${NC}"

    echo -ne "${C_PURP}Montando unidad...    ${NC}"
    sudo systemctl start rclone-zurg && echo -e "${C_GREEN}OK${NC}"

    ELAPSED=$(( SECONDS - START_TIME ))
    echo -e "\n${C_GREEN}${C_BOLD}✅ SISTEMA LISTO (${ELAPSED}s)${NC}"

    curl -s "http://192.168.1.28:32400/library/sections/all/refresh?X-Plex-Token=T1Yt_2oeWYA-d425gsR1" > /dev/null
    echo -e "${C_PURP}Solicitud de escaneo enviada a Plex${NC}"

    echo -e ""
    [[ "$OPCION" == "1" || "$OPCION" == "3" ]] && echo -ne "Plex:       " && link "http://app.plex.tv/desktop"
    [[ "$OPCION" == "2" || "$OPCION" == "3" ]] && echo -ne "Jellyfin:   " && link "http://localhost:8096"

    echo -ne "cli_debrid: " && link "http://localhost:5000"
    [[ "$ACT_SONARR" == "s" ]] && echo -ne "Sonarr:     " && link "http://localhost:8989"
    [[ "$ACT_SONARR" == "s" ]] && echo -ne "Bazarr:     " && link "http://localhost:6767"
    [[ "$ACT_RADARR" == "s" ]] && echo -ne "Radarr:     " && link "http://localhost:7878"
    echo -e ""

}

# Comando con (Sonnar + Radarr + Bazarr + Riven)

cine() {
C_CYAN='\033[0;36m'; C_PURP='\033[0;35m'; C_GREEN='\033[0;32m'; C_RED='\033[0;31m'; C_BOLD='\033[1m'; NC='\033[0m'

    echo -e "\n${C_CYAN}${C_BOLD}🎬 SERVICIOS${NC}"
    echo -e "${C_CYAN}1)${NC} Plex  ${C_CYAN}2)${NC} Jellyfin ${C_CYAN}3)${NC} Ambos"
    echo -ne "${C_BOLD}Selección: ${NC}"; read OPCION

    case $OPCION in
        1) SERVER="plex" ;; 2) SERVER="jellyfin" ;; 3) SERVER="plex jellyfin" ;;
        *) echo -e "${C_RED}Error: Opción inválida.${NC}"; return 1 ;;
    esac

    echo -ne "\n${C_PURP}¿Habilitar gestión de SERIES? [s/n]: ${NC}"; read ACT_SONARR
    echo -ne "${C_PURP}¿Habilitar gestión de PELÍCULAS? [s/n]: ${NC}"; read ACT_RADARR

    START_TIME=$SECONDS
    echo -e "\n${C_PURP}Iniciando infraestructura...${NC}"

    # Núcleo con la DB incluida
    CORE="zurg cli_debrid riven-db riven riven-frontend"

    if [[ "$ACT_SONARR" == "s" && "$ACT_RADARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $CORE sonarr bazarr radarr > /dev/null 2>&1
    elif [[ "$ACT_SONARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $CORE sonarr bazarr > /dev/null 2>&1
    elif [[ "$ACT_RADARR" == "s" ]]; then
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $CORE radarr > /dev/null 2>&1
    else
        docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $CORE > /dev/null 2>&1
    fi

    sleep 1
    docker compose -f /home/lk/cli_debrid/docker-compose.yml up -d $SERVER > /dev/null 2>&1

    echo -ne "${C_PURP}Sincronizando Zurg... ${NC}"
    while ! nc -z localhost 9999 > /dev/null 2>&1; do echo -ne "."; sleep 1; done
    echo -e " ${C_GREEN}OK${NC}"

    echo -ne "${C_PURP}Montando unidad...    ${NC}"
    sudo systemctl start rclone-zurg && echo -e "${C_GREEN}OK${NC}"

    echo -e "\n${C_GREEN}${C_BOLD}✅ SISTEMA LISTO${NC}"
    echo -e "Riven: http://localhost:3000"

}
