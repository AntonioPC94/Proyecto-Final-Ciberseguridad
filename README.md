# Proyecto-Final-Ciberseguridad

# Contexto

I.E.S Rafael Alberti quiere realizar un proyecto que engloba diferentes ámbitos. Para ello contrata a ¿Ciberseguros? G4., la cual realizará cada una de las partes.

# Objetivos del proyecto

- Diseñar y configurar un entorno virtual con vulnerabilidades específicas.

- Simular un incidente de seguridad mediante la explotación de vulnerabilidades.

- Realizar la adquisición de datos de forma segura y documentada tras el incidente.

- Llevar a cabo un análisis forense para identificar las causas del incidente.

- Elaborar informes detallados sobre la explotación, la adquisición de datos, el análisis forense y las posibilidades de mitigación.

# Descripción del proyecto

## Fase 1: Diseño y Simulación de Incidente de Seguridad

Se creará un entorno que emule una red empresarial con vulnerabilidades específicas. A continuación, simularán un ataque, documentando las técnicas y herramientas utilizadas.

En el entorno deberá existir al menos un cortafuegos en el punto donde tenga sentido para que pueda detectar el ataque simulado. No tiene por qué contener ninguna regla de bloqueo (ya que podría parar el ataque), sino que esté simplemente como mecanismo de registro de las acciones llevadas a cabo en el mismo.

## Fase 2: Adquisición de Datos

Inmediatamente después del incidente, se procederá a la adquisición de datos y evidencias de manera segura, siguiendo procedimientos que preserven la integridad y la cadena de custodia de las pruebas.

De forma paralela, se identificarán los registros correspondientes al ataque en el cortafuegos.

## Fase 3: Análisis Forense

Se analizarán las evidencias recolectadas para determinar cómo se llevó a cabo el ataque. Se identificarán las vulnerabilidades explotadas y se desarrollarán recomendaciones para mejorar la seguridad.

## Fase 4: Mitigación

Se identificarán cuáles son las medidas que habría que implementar para evitar que se pueda volver a realizar un ataque similar en el entorno.

Se implementará un playbook en Ansible que ejecute dichas medidas de remediación.
