# Exposé : La Programmation des Calculateurs Automobiles

## Table des Matières
1. [Introduction](#introduction)
2. [Qu'est-ce qu'un Calculateur Automobile ?](#quest-ce-quun-calculateur-automobile)
3. [Architecture des Calculateurs](#architecture-des-calculateurs)
4. [Langages de Programmation Utilisés](#langages-de-programmation-utilisés)
5. [Protocoles de Communication](#protocoles-de-communication)
6. [Normes et Standards](#normes-et-standards)
7. [Processus de Développement](#processus-de-développement)
8. [Sécurité et Fiabilité](#sécurité-et-fiabilité)
9. [Exemples Pratiques](#exemples-pratiques)
10. [Défis et Perspectives](#défis-et-perspectives)
11. [Conclusion](#conclusion)

---

## Introduction

Les calculateurs automobiles, également appelés **ECU (Electronic Control Units)**, sont des systèmes embarqués essentiels dans les véhicules modernes. Ils contrôlent tout, du moteur aux systèmes de sécurité, en passant par le confort et l'infodivertissement.

### Chiffres Clés
- Un véhicule moderne contient **70 à 100 ECU**
- Plus de **100 millions de lignes de code** dans les véhicules haut de gamme
- Marché estimé à **50 milliards de dollars** en 2025

---

## Qu'est-ce qu'un Calculateur Automobile ?

### Définition
Un calculateur automobile est un système électronique embarqué qui :
- **Collecte** des données via des capteurs
- **Traite** ces informations en temps réel
- **Contrôle** des actionneurs pour optimiser les performances

### Types de Calculateurs

#### 1. **ECU Moteur (Engine Control Unit)**
- Gestion de l'injection
- Contrôle de l'allumage
- Optimisation de la consommation

#### 2. **TCU (Transmission Control Unit)**
- Gestion de la boîte de vitesses
- Optimisation des changements de rapports

#### 3. **ABS/ESP**
- Système de freinage antiblocage
- Contrôle de stabilité

#### 4. **BCM (Body Control Module)**
- Éclairage
- Verrouillage centralisé
- Climatisation

#### 5. **ADAS (Advanced Driver Assistance Systems)**
- Aide au stationnement
- Régulateur de vitesse adaptatif
- Détection de collision

---

## Architecture des Calculateurs

### Composants Matériels

```
┌─────────────────────────────────────┐
│     Calculateur Automobile (ECU)    │
├─────────────────────────────────────┤
│  ┌───────────────────────────────┐  │
│  │   Microcontrôleur (MCU)       │  │
│  │   - CPU (32-bit, 64-bit)      │  │
│  │   - RAM (quelques MB)         │  │
│  │   - Flash (plusieurs MB)      │  │
│  └───────────────────────────────┘  │
│                                     │
│  ┌───────────────────────────────┐  │
│  │   Interfaces d'Entrée/Sortie  │  │
│  │   - CAN Bus                   │  │
│  │   - LIN Bus                   │  │
│  │   - FlexRay                   │  │
│  │   - Ethernet Automotive       │  │
│  └───────────────────────────────┘  │
│                                     │
│  ┌───────────────────────────────┐  │
│  │   Capteurs & Actionneurs      │  │
│  │   - Analogiques (ADC)         │  │
│  │   - Numériques (GPIO)         │  │
│  │   - PWM                       │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### Microcontrôleurs Populaires
- **Infineon AURIX** (TriCore)
- **NXP S32** (ARM Cortex)
- **Renesas RH850**
- **STMicroelectronics SPC5**

---

## Langages de Programmation Utilisés

### 1. **C/C++**
Le langage dominant pour la programmation embarquée automobile.

**Avantages :**
- Performance optimale
- Contrôle bas niveau
- Large écosystème d'outils

**Exemple : Contrôle d'injection**
```c
#include <stdint.h>

// Structure pour les paramètres moteur
typedef struct {
    uint16_t rpm;           // Tours par minute
    uint8_t throttle;       // Position accélérateur (0-100%)
    int16_t temperature;    // Température moteur (°C)
    uint16_t pressure;      // Pression d'admission (mbar)
} EngineParams;

// Calcul du temps d'injection
uint16_t calculate_injection_time(EngineParams* params) {
    // Formule simplifiée
    uint16_t base_time = (params->throttle * 100) / params->rpm;
    
    // Correction température
    if (params->temperature < 20) {
        base_time *= 1.2;  // Enrichissement à froid
    }
    
    // Correction pression
    base_time = (base_time * params->pressure) / 1000;
    
    return base_time;
}

// Fonction principale de contrôle moteur
void engine_control_task(void) {
    EngineParams params;
    
    // Lecture des capteurs
    params.rpm = read_rpm_sensor();
    params.throttle = read_throttle_position();
    params.temperature = read_temperature_sensor();
    params.pressure = read_pressure_sensor();
    
    // Calcul et application
    uint16_t injection_time = calculate_injection_time(&params);
    set_injector_pulse_width(injection_time);
}
```

### 2. **MATLAB/Simulink**
Utilisé pour la modélisation et la génération de code automatique.

**Avantages :**
- Simulation avant implémentation
- Génération de code certifié
- Validation Model-in-the-Loop (MIL) et Software-in-the-Loop (SIL)

### 3. **AUTOSAR C**
Standard pour l'architecture logicielle automobile.

**Exemple : Configuration AUTOSAR**
```c
// Runnable Entity pour contrôle ABS
FUNC(void, RTE_CODE) ABS_Control_Runnable(void) {
    // Lecture des données via RTE
    WheelSpeed_Type wheel_speeds[4];
    Rte_Read_WheelSpeed_FL(&wheel_speeds[0]);
    Rte_Read_WheelSpeed_FR(&wheel_speeds[1]);
    Rte_Read_WheelSpeed_RL(&wheel_speeds[2]);
    Rte_Read_WheelSpeed_RR(&wheel_speeds[3]);
    
    // Algorithme ABS
    boolean abs_active = FALSE;
    for (uint8_t i = 0; i < 4; i++) {
        if (wheel_speeds[i].is_locked) {
            abs_active = TRUE;
            // Réduction pression de freinage
            Rte_Write_BrakePressure(i, REDUCED_PRESSURE);
        }
    }
    
    // Mise à jour du statut
    Rte_Write_ABS_Status(abs_active);
}
```

### 4. **Python**
Utilisé pour les outils de test, simulation et analyse de données.

**Exemple : Analyse de données CAN**
```python
import can
import pandas as pd
import matplotlib.pyplot as plt

class CANAnalyzer:
    def __init__(self, interface='socketcan', channel='can0'):
        self.bus = can.interface.Bus(channel=channel, 
                                      bustype=interface)
        self.data = []
    
    def capture_messages(self, duration=10):
        """Capture des messages CAN pendant une durée donnée"""
        print(f"Capture en cours pendant {duration} secondes...")
        
        for msg in self.bus:
            timestamp = msg.timestamp
            can_id = msg.arbitration_id
            data = msg.data
            
            self.data.append({
                'timestamp': timestamp,
                'id': hex(can_id),
                'data': data.hex()
            })
            
            if timestamp > duration:
                break
    
    def analyze_rpm(self):
        """Analyse des données RPM (ID 0x200)"""
        rpm_data = [d for d in self.data if d['id'] == '0x200']
        
        # Extraction et conversion
        rpm_values = []
        for msg in rpm_data:
            # RPM sur 2 octets (big endian)
            rpm = int(msg['data'][0:4], 16)
            rpm_values.append(rpm)
        
        # Visualisation
        plt.figure(figsize=(10, 6))
        plt.plot(rpm_values)
        plt.title('Évolution du Régime Moteur')
        plt.xlabel('Échantillon')
        plt.ylabel('RPM')
        plt.grid(True)
        plt.savefig('rpm_analysis.png')
        
        return rpm_values

# Utilisation
analyzer = CANAnalyzer()
analyzer.capture_messages(duration=30)
rpm_data = analyzer.analyze_rpm()
```

---

## Protocoles de Communication

### 1. **CAN (Controller Area Network)**

**Caractéristiques :**
- Vitesse : 125 kbit/s à 1 Mbit/s
- Bus différentiel (CAN-H, CAN-L)
- Priorité basée sur l'identifiant

**Exemple d'implémentation :**
```c
#include "can_driver.h"

// Configuration CAN
void init_can_bus(void) {
    CAN_Config config = {
        .baudrate = CAN_500KBPS,
        .mode = CAN_MODE_NORMAL,
        .tx_buffer_size = 32,
        .rx_buffer_size = 64
    };
    
    CAN_Init(CAN_CHANNEL_0, &config);
}

// Envoi d'un message CAN
void send_engine_data(uint16_t rpm, uint8_t temp) {
    CAN_Message msg;
    msg.id = 0x200;  // ID pour données moteur
    msg.dlc = 8;     // 8 octets de données
    
    // Encodage des données
    msg.data[0] = (rpm >> 8) & 0xFF;  // RPM high byte
    msg.data[1] = rpm & 0xFF;          // RPM low byte
    msg.data[2] = temp;                // Température
    msg.data[3] = 0x00;                // Réservé
    msg.data[4] = 0x00;
    msg.data[5] = 0x00;
    msg.data[6] = 0x00;
    msg.data[7] = 0x00;
    
    CAN_Transmit(CAN_CHANNEL_0, &msg);
}

// Réception d'un message CAN
void can_receive_callback(CAN_Message* msg) {
    switch(msg->id) {
        case 0x100:  // Commande accélérateur
            handle_throttle_command(msg->data);
            break;
        case 0x150:  // Commande freinage
            handle_brake_command(msg->data);
            break;
        default:
            // Message non géré
            break;
    }
}
```

### 2. **LIN (Local Interconnect Network)**
- Bus série simple maître-esclave
- Vitesse : jusqu'à 20 kbit/s
- Utilisé pour fonctions non critiques (sièges, rétroviseurs)

### 3. **FlexRay**
- Haute vitesse : jusqu'à 10 Mbit/s
- Déterministe et tolérant aux pannes
- Utilisé pour systèmes critiques (direction, suspension)

### 4. **Ethernet Automotive**
- 100 Mbit/s à 1 Gbit/s
- Protocole AVB/TSN pour temps réel
- Futur des architectures véhicules

---

## Normes et Standards

### 1. **AUTOSAR (AUTomotive Open System ARchitecture)**

Architecture logicielle standardisée en couches :

```
┌─────────────────────────────────────┐
│    Application Layer (SWC)          │
│  - Logique métier                   │
│  - Algorithmes de contrôle          │
├─────────────────────────────────────┤
│    RTE (Runtime Environment)        │
│  - Interface entre couches          │
├─────────────────────────────────────┤
│    Basic Software (BSW)             │
│  ┌─────────────────────────────┐   │
│  │  Services Layer             │   │
│  │  - OS, Memory, Diagnostics  │   │
│  ├─────────────────────────────┤   │
│  │  ECU Abstraction Layer      │   │
│  │  - Drivers abstraits        │   │
│  ├─────────────────────────────┤   │
│  │  Microcontroller Abstraction│   │
│  │  - Drivers spécifiques MCU  │   │
│  └─────────────────────────────┘   │
├─────────────────────────────────────┤
│    Hardware (Microcontroller)       │
└─────────────────────────────────────┘
```

### 2. **ISO 26262 (Sécurité Fonctionnelle)**

Niveaux ASIL (Automotive Safety Integrity Level) :
- **ASIL A** : Risque faible (éclairage)
- **ASIL B** : Risque moyen (essuie-glaces)
- **ASIL C** : Risque élevé (ABS)
- **ASIL D** : Risque très élevé (airbags, direction)

**Exigences pour ASIL D :**
- Couverture de test > 99%
- Analyse FMEA (Failure Mode and Effects Analysis)
- Redondance matérielle et logicielle

### 3. **MISRA C**

Règles de codage pour la sécurité :
```c
// ✓ CONFORME MISRA
uint16_t calculate_speed(uint16_t wheel_rpm, uint8_t gear_ratio) {
    uint16_t speed;
    
    if (gear_ratio != 0U) {  // Vérification division par zéro
        speed = (wheel_rpm * WHEEL_CIRCUMFERENCE) / gear_ratio;
    } else {
        speed = 0U;
    }
    
    return speed;
}

// ✗ NON CONFORME MISRA
int calculate_speed_bad(int rpm, int ratio) {
    return rpm / ratio;  // Pas de vérification, types signés
}
```

### 4. **UDS (Unified Diagnostic Services) - ISO 14229**

Protocole de diagnostic standardisé :
```c
// Services UDS
#define UDS_SERVICE_DIAGNOSTIC_SESSION    0x10
#define UDS_SERVICE_ECU_RESET             0x11
#define UDS_SERVICE_READ_DATA_BY_ID       0x22
#define UDS_SERVICE_WRITE_DATA_BY_ID      0x2E
#define UDS_SERVICE_ROUTINE_CONTROL       0x31

// Exemple de lecture de données
void uds_read_vin(uint8_t* response) {
    uint8_t request[] = {
        UDS_SERVICE_READ_DATA_BY_ID,
        0xF1, 0x90  // DID pour VIN
    };
    
    send_uds_request(request, sizeof(request));
    receive_uds_response(response);
}
```

---

## Processus de Développement

### Cycle en V

```
Spécifications      ═══════════════════════════════>  Tests Système
     │                                                      ▲
     ▼                                                      │
Architecture        ═══════════════════════════════>  Tests Intégration
     │                                                      ▲
     ▼                                                      │
Conception          ═══════════════════════════════>  Tests Unitaires
     │                                                      ▲
     ▼                                                      │
     └──────────────────> Implémentation ──────────────────┘
```

### Étapes Clés

#### 1. **Modélisation (MATLAB/Simulink)**
```matlab
% Modèle de contrôle de vitesse
function throttle = cruise_control(target_speed, current_speed)
    % Paramètres PID
    Kp = 0.5;
    Ki = 0.1;
    Kd = 0.05;
    
    persistent integral;
    persistent prev_error;
    
    if isempty(integral)
        integral = 0;
        prev_error = 0;
    end
    
    % Calcul erreur
    error = target_speed - current_speed;
    integral = integral + error;
    derivative = error - prev_error;
    
    % Commande PID
    throttle = Kp*error + Ki*integral + Kd*derivative;
    
    % Saturation
    throttle = max(0, min(100, throttle));
    
    prev_error = error;
end
```

#### 2. **Génération de Code Automatique**
- Embedded Coder (MATLAB)
- TargetLink (dSPACE)
- ASCET (ETAS)

#### 3. **Tests MIL/SIL/PIL/HIL**

**MIL (Model-in-the-Loop) :**
- Test du modèle Simulink
- Validation des algorithmes

**SIL (Software-in-the-Loop) :**
- Test du code généré sur PC
- Vérification de la génération

**PIL (Processor-in-the-Loop) :**
- Test sur le microcontrôleur cible
- Validation des performances

**HIL (Hardware-in-the-Loop) :**
- Test avec matériel réel simulé
- Validation complète du système

#### 4. **Flashage et Calibration**
```python
# Script de flashage ECU
import isotp
import udsoncan

class ECUFlasher:
    def __init__(self, can_interface):
        self.tp = isotp.socket()
        self.tp.bind(can_interface, isotp.Address(
            rxid=0x7E8, txid=0x7E0
        ))
        
    def enter_programming_mode(self):
        """Passage en mode programmation"""
        # Session de programmation
        request = [0x10, 0x02]
        self.tp.send(bytes(request))
        response = self.tp.recv()
        
        if response[0] == 0x50:
            print("Mode programmation activé")
            return True
        return False
    
    def flash_memory(self, binary_file):
        """Flashage de la mémoire"""
        with open(binary_file, 'rb') as f:
            data = f.read()
        
        # Effacement mémoire
        self.erase_memory()
        
        # Écriture par blocs
        block_size = 256
        for i in range(0, len(data), block_size):
            block = data[i:i+block_size]
            self.write_block(i, block)
            print(f"Progression: {i/len(data)*100:.1f}%")
        
        print("Flashage terminé")
    
    def verify_checksum(self):
        """Vérification de l'intégrité"""
        request = [0x31, 0x01, 0x02, 0x02]  # Routine checksum
        self.tp.send(bytes(request))
        response = self.tp.recv()
        
        return response[0] == 0x71

# Utilisation
flasher = ECUFlasher('can0')
if flasher.enter_programming_mode():
    flasher.flash_memory('ecu_firmware.bin')
    if flasher.verify_checksum():
        print("✓ Flashage réussi")
```

---

## Sécurité et Fiabilité

### 1. **Techniques de Sécurité Fonctionnelle**

#### Redondance
```c
// Calcul redondant pour ASIL D
typedef struct {
    uint16_t value_primary;
    uint16_t value_secondary;
    uint16_t checksum;
} SafeValue;

SafeValue safe_calculate_speed(uint16_t rpm) {
    SafeValue result;
    
    // Calcul principal
    result.value_primary = rpm * WHEEL_CIRCUMFERENCE / 1000;
    
    // Calcul redondant (algorithme différent)
    result.value_secondary = (rpm / 1000) * WHEEL_CIRCUMFERENCE;
    
    // Checksum
    result.checksum = result.value_primary ^ result.value_secondary;
    
    return result;
}

boolean verify_safe_value(SafeValue* val) {
    // Vérification cohérence
    uint16_t diff = abs(val->value_primary - val->value_secondary);
    if (diff > TOLERANCE) {
        return FALSE;  // Erreur détectée
    }
    
    // Vérification checksum
    if ((val->value_primary ^ val->value_secondary) != val->checksum) {
        return FALSE;
    }
    
    return TRUE;
}
```

#### Watchdog
```c
// Configuration du watchdog
void init_watchdog(void) {
    WDG_Config config = {
        .timeout_ms = 100,
        .mode = WDG_MODE_WINDOW,
        .window_start_ms = 50
    };
    
    WDG_Init(&config);
}

// Tâche principale avec rafraîchissement watchdog
void main_task(void) {
    while(1) {
        // Traitement
        process_sensor_data();
        update_actuators();
        
        // Rafraîchissement watchdog
        WDG_Refresh();
        
        // Attente prochaine période
        OS_WaitEvent(TASK_PERIOD_EVENT);
    }
}
```

### 2. **Cybersécurité Automobile**

#### Authentification des Messages
```c
#include "crypto_lib.h"

// Envoi de message authentifié
void send_authenticated_message(uint32_t msg_id, uint8_t* data, uint8_t len) {
    uint8_t mac[16];  // Message Authentication Code
    
    // Calcul du MAC (HMAC-SHA256)
    hmac_sha256(SECRET_KEY, KEY_LENGTH, data, len, mac);
    
    // Construction du message
    CAN_Message msg;
    msg.id = msg_id;
    msg.dlc = len + 4;  // Données + 4 octets de MAC
    
    memcpy(msg.data, data, len);
    memcpy(&msg.data[len], mac, 4);  // Troncature à 4 octets
    
    CAN_Transmit(&msg);
}

// Vérification du message reçu
boolean verify_message(CAN_Message* msg) {
    uint8_t received_mac[4];
    uint8_t calculated_mac[16];
    
    // Extraction du MAC
    uint8_t data_len = msg->dlc - 4;
    memcpy(received_mac, &msg->data[data_len], 4);
    
    // Calcul du MAC attendu
    hmac_sha256(SECRET_KEY, KEY_LENGTH, msg->data, data_len, calculated_mac);
    
    // Comparaison
    return (memcmp(received_mac, calculated_mac, 4) == 0);
}
```

#### Secure Boot
```c
// Vérification de la signature au démarrage
boolean verify_firmware_signature(void) {
    uint8_t* firmware_start = (uint8_t*)FLASH_START_ADDRESS;
    uint32_t firmware_size = FLASH_SIZE - SIGNATURE_SIZE;
    uint8_t* signature = (uint8_t*)(FLASH_START_ADDRESS + firmware_size);
    
    // Vérification RSA-2048
    return rsa_verify(PUBLIC_KEY, firmware_start, firmware_size, signature);
}

void bootloader_main(void) {
    // Vérification de l'intégrité
    if (!verify_firmware_signature()) {
        // Firmware corrompu ou non autorisé
        enter_safe_mode();
        return;
    }
    
    // Démarrage du firmware
    jump_to_application();
}
```

---

## Exemples Pratiques

### Projet 1 : Système de Contrôle de Température Moteur

```c
#include "adc.h"
#include "pwm.h"
#include "can.h"

// Constantes
#define TEMP_SENSOR_CHANNEL     ADC_CH_0
#define FAN_PWM_CHANNEL         PWM_CH_1
#define TEMP_THRESHOLD_LOW      85  // °C
#define TEMP_THRESHOLD_HIGH     95  // °C
#define TEMP_CRITICAL           105 // °C

// Variables globales
static int16_t engine_temp = 0;
static uint8_t fan_speed = 0;

// Lecture de la température
int16_t read_engine_temperature(void) {
    uint16_t adc_value = ADC_Read(TEMP_SENSOR_CHANNEL);
    
    // Conversion ADC vers température (exemple linéaire)
    // Formule : T = (ADC * 200 / 4095) - 40
    int16_t temp = ((int32_t)adc_value * 200 / 4095) - 40;
    
    return temp;
}

// Contrôle du ventilateur
void control_cooling_fan(int16_t temperature) {
    uint8_t new_fan_speed;
    
    if (temperature < TEMP_THRESHOLD_LOW) {
        // Ventilateur arrêté
        new_fan_speed = 0;
    } 
    else if (temperature < TEMP_THRESHOLD_HIGH) {
        // Vitesse proportionnelle
        new_fan_speed = ((temperature - TEMP_THRESHOLD_LOW) * 100) / 
                        (TEMP_THRESHOLD_HIGH - TEMP_THRESHOLD_LOW);
    } 
    else if (temperature < TEMP_CRITICAL) {
        // Vitesse maximale
        new_fan_speed = 100;
    } 
    else {
        // Température critique : mode sécurité
        new_fan_speed = 100;
        trigger_engine_protection();
    }
    
    // Application de la commande PWM
    if (new_fan_speed != fan_speed) {
        fan_speed = new_fan_speed;
        PWM_SetDutyCycle(FAN_PWM_CHANNEL, fan_speed);
    }
}

// Envoi des données sur le bus CAN
void send_temperature_data(void) {
    CAN_Message msg;
    msg.id = 0x210;  // ID température moteur
    msg.dlc = 3;
    
    msg.data[0] = (uint8_t)(engine_temp + 40);  // Offset pour valeurs positives
    msg.data[1] = fan_speed;
    msg.data[2] = (engine_temp > TEMP_CRITICAL) ? 0x01 : 0x00;  // Alerte
    
    CAN_Transmit(CAN_CHANNEL_0, &msg);
}

// Tâche cyclique (appelée toutes les 100ms)
void temperature_control_task(void) {
    // Lecture capteur
    engine_temp = read_engine_temperature();
    
    // Contrôle ventilateur
    control_cooling_fan(engine_temp);
    
    // Communication CAN
    send_temperature_data();
}

// Protection moteur en cas de surchauffe
void trigger_engine_protection(void) {
    // Réduction de puissance
    CAN_Message msg;
    msg.id = 0x100;  // Commande ECU moteur
    msg.dlc = 2;
    msg.data[0] = 0x01;  // Code : limitation puissance
    msg.data[1] = 50;     // Limitation à 50%
    
    CAN_Transmit(CAN_CHANNEL_0, &msg);
    
    // Allumage du voyant
    set_warning_light(WARNING_TEMP, TRUE);
}
```

### Projet 2 : Système Anti-Collision (ADAS)

```c
#include "radar_sensor.h"
#include "camera.h"
#include "brake_actuator.h"

// Structures de données
typedef struct {
    float distance;      // Distance en mètres
    float relative_speed; // Vitesse relative en m/s
    float angle;         // Angle en degrés
    uint8_t confidence;  // Niveau de confiance (0-100%)
} DetectedObject;

typedef struct {
    float ttc;           // Time To Collision (secondes)
    uint8_t risk_level;  // 0: Aucun, 1: Faible, 2: Moyen, 3: Élevé
    boolean brake_required;
} CollisionRisk;

// Fusion de données radar et caméra
DetectedObject sensor_fusion(RadarData* radar, CameraData* camera) {
    DetectedObject object;
    
    // Données radar (précision distance/vitesse)
    object.distance = radar->distance;
    object.relative_speed = radar->doppler_velocity;
    
    // Données caméra (précision angle/classification)
    object.angle = camera->object_angle;
    
    // Fusion de confiance
    object.confidence = (radar->snr > 10 && camera->detection_score > 0.7) 
                        ? 90 : 60;
    
    return object;
}

// Calcul du risque de collision
CollisionRisk assess_collision_risk(DetectedObject* object, float vehicle_speed) {
    CollisionRisk risk = {0};
    
    // Calcul du Time To Collision
    if (object->relative_speed < -0.5) {  // Objet se rapproche
        risk.ttc = object->distance / (-object->relative_speed);
    } else {
        risk.ttc = 999.0;  // Pas de collision imminente
    }
    
    // Évaluation du niveau de risque
    if (risk.ttc > 5.0) {
        risk.risk_level = 0;  // Aucun risque
    } else if (risk.ttc > 3.0) {
        risk.risk_level = 1;  // Risque faible - alerte
    } else if (risk.ttc > 1.5) {
        risk.risk_level = 2;  // Risque moyen - pré-freinage
    } else {
        risk.risk_level = 3;  // Risque élevé - freinage d'urgence
    }
    
    // Décision de freinage
    risk.brake_required = (risk.risk_level >= 2) && 
                          (object->confidence > 70);
    
    return risk;
}

// Contrôle du freinage automatique
void automatic_emergency_braking(CollisionRisk* risk) {
    static uint8_t brake_level = 0;
    
    switch(risk->risk_level) {
        case 0:
        case 1:
            // Pas de freinage
            brake_level = 0;
            break;
            
        case 2:
            // Pré-freinage léger
            brake_level = 30;
            activate_warning_sound();
            break;
            
        case 3:
            // Freinage d'urgence maximal
            brake_level = 100;
            activate_warning_sound();
            activate_hazard_lights();
            break;
    }
    
    // Application du freinage
    if (brake_level > 0) {
        apply_brake_pressure(brake_level);
        log_aeb_event(risk);
    }
}

// Tâche principale ADAS (50ms)
void adas_collision_avoidance_task(void) {
    RadarData radar_data;
    CameraData camera_data;
    
    // Acquisition des données capteurs
    radar_data = read_radar_sensor();
    camera_data = read_camera_data();
    
    // Fusion de données
    DetectedObject object = sensor_fusion(&radar_data, &camera_data);
    
    // Évaluation du risque
    float vehicle_speed = get_vehicle_speed();
    CollisionRisk risk = assess_collision_risk(&object, vehicle_speed);
    
    // Action si nécessaire
    if (risk.brake_required) {
        automatic_emergency_braking(&risk);
    }
    
    // Communication avec autres ECU
    send_adas_status_can(risk.risk_level, object.distance);
}
```

---

## Défis et Perspectives

### Défis Actuels

#### 1. **Complexité Croissante**
- Augmentation exponentielle du code
- Intégration de multiples systèmes
- Gestion des dépendances

#### 2. **Cybersécurité**
- Protection contre les attaques
- Mises à jour OTA sécurisées
- Conformité UNECE R155/R156

#### 3. **Temps Réel Strict**
- Latences critiques (< 1ms pour certains systèmes)
- Déterminisme requis
- Gestion des priorités

#### 4. **Validation et Certification**
- Tests exhaustifs (millions de km)
- Conformité ISO 26262
- Coûts de certification élevés

### Perspectives Futures

#### 1. **Architecture Centralisée**
```
Ancienne Architecture (Distribuée)
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ECU 1│ │ECU 2│ │ECU 3│ │ECU N│
└──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘
   └───────┴───────┴───────┘
         CAN Bus

Nouvelle Architecture (Centralisée)
        ┌─────────────┐
        │   Central   │
        │  Computer   │
        │  (HPC)      │
        └──────┬──────┘
               │ Ethernet
    ┌──────────┼──────────┐
    │          │          │
┌───▼───┐  ┌──▼───┐  ┌───▼───┐
│Zone 1 │  │Zone 2│  │Zone 3 │
│Gateway│  │Gateway│ │Gateway│
└───────┘  └──────┘  └───────┘
```

#### 2. **Intelligence Artificielle**
```python
# Exemple : Détection d'objets par Deep Learning
import tensorflow as tf
import numpy as np

class ObjectDetectionECU:
    def __init__(self, model_path):
        # Chargement du modèle TensorFlow Lite
        self.interpreter = tf.lite.Interpreter(model_path=model_path)
        self.interpreter.allocate_tensors()
        
        self.input_details = self.interpreter.get_input_details()
        self.output_details = self.interpreter.get_output_details()
    
    def detect_objects(self, camera_frame):
        # Prétraitement de l'image
        input_data = self.preprocess_image(camera_frame)
        
        # Inférence
        self.interpreter.set_tensor(
            self.input_details[0]['index'], 
            input_data
        )
        self.interpreter.invoke()
        
        # Récupération des résultats
        boxes = self.interpreter.get_tensor(
            self.output_details[0]['index']
        )
        classes = self.interpreter.get_tensor(
            self.output_details[1]['index']
        )
        scores = self.interpreter.get_tensor(
            self.output_details[2]['index']
        )
        
        return self.postprocess_detections(boxes, classes, scores)
    
    def preprocess_image(self, frame):
        # Redimensionnement et normalisation
        resized = cv2.resize(frame, (300, 300))
        normalized = (resized - 127.5) / 127.5
        return np.expand_dims(normalized, axis=0).astype(np.float32)
```

#### 3. **Véhicules Autonomes**

Niveaux d'autonomie SAE :
- **Niveau 0** : Aucune automatisation
- **Niveau 1** : Assistance (régulateur adaptatif)
- **Niveau 2** : Automatisation partielle (Tesla Autopilot)
- **Niveau 3** : Automatisation conditionnelle
- **Niveau 4** : Haute automatisation
- **Niveau 5** : Automatisation complète

#### 4. **Over-The-Air (OTA) Updates**
```python
# Système de mise à jour OTA
class OTAUpdateManager:
    def __init__(self, ecu_id, server_url):
        self.ecu_id = ecu_id
        self.server_url = server_url
        self.current_version = self.get_current_version()
    
    def check_for_updates(self):
        """Vérification des mises à jour disponibles"""
        response = requests.get(
            f"{self.server_url}/api/updates",
            params={'ecu_id': self.ecu_id, 'version': self.current_version}
        )
        
        if response.status_code == 200:
            update_info = response.json()
            if update_info['update_available']:
                return update_info
        return None
    
    def download_update(self, update_info):
        """Téléchargement du firmware"""
        url = update_info['download_url']
        signature = update_info['signature']
        
        # Téléchargement avec reprise
        firmware_data = self.download_with_resume(url)
        
        # Vérification de la signature
        if not self.verify_signature(firmware_data, signature):
            raise SecurityError("Signature invalide")
        
        return firmware_data
    
    def install_update(self, firmware_data):
        """Installation de la mise à jour"""
        # Sauvegarde de l'ancienne version
        self.backup_current_firmware()
        
        # Installation
        try:
            self.flash_firmware(firmware_data)
            self.verify_installation()
            print("✓ Mise à jour installée avec succès")
        except Exception as e:
            # Rollback en cas d'erreur
            self.restore_backup()
            raise UpdateError(f"Échec de l'installation: {e}")
```

#### 5. **Software-Defined Vehicle**
- Séparation matériel/logiciel
- Fonctionnalités activables par logiciel
- Personnalisation du véhicule

---

## Conclusion

### Points Clés

1. **Complexité Technique**
   - Systèmes temps réel critiques
   - Multiples protocoles de communication
   - Contraintes de sécurité strictes

2. **Normes Rigoureuses**
   - AUTOSAR pour l'architecture
   - ISO 26262 pour la sécurité fonctionnelle
   - MISRA C pour la qualité du code

3. **Évolution Rapide**
   - Électrification des véhicules
   - Conduite autonome
   - Connectivité et services

4. **Compétences Requises**
   - Programmation embarquée (C/C++)
   - Connaissance des protocoles automobiles
   - Compréhension des systèmes mécaniques
   - Maîtrise des outils de développement

### Opportunités de Carrière

- **Ingénieur Logiciel Embarqué Automobile**
- **Architecte Systèmes AUTOSAR**
- **Ingénieur Validation/Test**
- **Spécialiste Cybersécurité Automobile**
- **Ingénieur ADAS/Véhicules Autonomes**

### Ressources pour Approfondir

**Livres :**
- "Automotive Software Engineering" - Jörg Schäuffele
- "Understanding Automotive Electronics" - William Ribbens

**Standards :**
- AUTOSAR : www.autosar.org
- ISO 26262 : www.iso.org

**Outils :**
- Vector CANoe/CANalyzer
- MATLAB/Simulink
- dSPACE TargetLink
- ETAS ASCET

**Communautés :**
- SAE International
- IEEE Vehicular Technology Society

---

## Questions ?

Merci pour votre attention !

---

**Auteur :** Exposé sur la Programmation des Calculateurs Automobiles  
**Date :** Novembre 2025  
**Version :** 1.0
