# REST API

Спецификация OpenAPI 3.0.3. Файл в репозитории: docs/05-api.yaml.

```yaml
openapi: 3.0.3
info:
  title: Recommendation Service API вЂ” Р±Р°РЅРє В«РЎС‚Р°СЂВ»
  description: |
    РЎРµСЂРІРёСЃ СЂРµРєРѕРјРµРЅРґР°С†РёР№ Р±Р°РЅРєРѕРІСЃРєРёС… РїСЂРѕРґСѓРєС‚РѕРІ. РџРѕ РёРґРµРЅС‚РёС„РёРєР°С‚РѕСЂСѓ РєР»РёРµРЅС‚Р° РІРѕР·РІСЂР°С‰Р°РµС‚ СЃРїРёСЃРѕРє
    РїСЂРѕРґСѓРєС‚РѕРІ, РїСЂР°РІРёР»Р° РєРѕС‚РѕСЂС‹С… РєР»РёРµРЅС‚ СѓРґРѕРІР»РµС‚РІРѕСЂСЏРµС‚.

    РџСЂР°РІРёР»Р° Р±С‹РІР°СЋС‚ РґРІСѓС… РІРёРґРѕРІ:
      * С„РёРєСЃРёСЂРѕРІР°РЅРЅС‹Рµ вЂ” Р·Р°РґР°РЅС‹ РІ РєРѕРґРµ (Invest 500, Top Saving, РџСЂРѕСЃС‚РѕР№ РєСЂРµРґРёС‚);
      * РґРёРЅР°РјРёС‡РµСЃРєРёРµ вЂ” С…СЂР°РЅСЏС‚СЃСЏ РІРѕ РІС‚РѕСЂРѕР№ Р±Р°Р·Рµ Рё РґРѕР±Р°РІР»СЏСЋС‚СЃСЏ С‡РµСЂРµР· API /rule.

    Р”РёРЅР°РјРёС‡РµСЃРєРѕРµ РїСЂР°РІРёР»Рѕ вЂ” РјР°СЃСЃРёРІ Р·Р°РїСЂРѕСЃРѕРІ. РљР°Р¶РґС‹Р№ Р·Р°РїСЂРѕСЃ РїСЂРѕРІРµСЂСЏРµС‚СЃСЏ РѕС‚РґРµР»СЊРЅРѕ Рё РІРѕР·РІСЂР°С‰Р°РµС‚
    true РёР»Рё false. РџСЂР°РІРёР»Рѕ РІС‹РїРѕР»РЅРµРЅРѕ, РєРѕРіРґР° РІСЃРµ Р·Р°РїСЂРѕСЃС‹ РІРµСЂРЅСѓР»Рё true. РњРѕРґРёС„РёРєР°С‚РѕСЂ negate
    РёРЅРІРµСЂС‚РёСЂСѓРµС‚ СЂРµР·СѓР»СЊС‚Р°С‚ Р·Р°РїСЂРѕСЃР°.

    РџРѕРґРґРµСЂР¶РёРІР°РµРјС‹Рµ Р·Р°РїСЂРѕСЃС‹:
      * USER_OF вЂ” Сѓ РїРѕР»СЊР·РѕРІР°С‚РµР»СЏ РµСЃС‚СЊ С…РѕС‚СЏ Р±С‹ РѕРґРЅР° С‚СЂР°РЅР·Р°РєС†РёСЏ РїРѕ РїСЂРѕРґСѓРєС‚Сѓ С‚РёРїР° X;
      * ACTIVE_USER_OF вЂ” Сѓ РїРѕР»СЊР·РѕРІР°С‚РµР»СЏ РЅРµ РјРµРЅСЊС€Рµ РїСЏС‚Рё С‚СЂР°РЅР·Р°РєС†РёР№ РїРѕ РїСЂРѕРґСѓРєС‚Сѓ С‚РёРїР° X;
      * TRANSACTION_SUM_COMPARE вЂ” СЃСѓРјРјР° С‚СЂР°РЅР·Р°РєС†РёР№ С‚РёРїР° Y РїРѕ РїСЂРѕРґСѓРєС‚Р°Рј С‚РёРїР° X
        СЃСЂР°РІРЅРёРІР°РµС‚СЃСЏ СЃ РєРѕРЅСЃС‚Р°РЅС‚РѕР№ C;
      * TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW вЂ” СЃСѓРјРјР° РїРѕРїРѕР»РЅРµРЅРёР№ РїРѕ РїСЂРѕРґСѓРєС‚Р°Рј С‚РёРїР° X
        СЃСЂР°РІРЅРёРІР°РµС‚СЃСЏ СЃ СЃСѓРјРјРѕР№ С‚СЂР°С‚ РїРѕ РїСЂРѕРґСѓРєС‚Р°Рј С‚РѕРіРѕ Р¶Рµ С‚РёРїР°.
  version: 0.2.0
  contact:
    name: Dmitriy
    email: d.sherin@list.ru
servers:
  - url: http://localhost:8080
    description: Р›РѕРєР°Р»СЊРЅС‹Р№ Р·Р°РїСѓСЃРє
paths:
  /recommendation/{user_id}:
    get:
      summary: РџРѕР»СѓС‡РёС‚СЊ СЂРµРєРѕРјРµРЅРґР°С†РёРё РґР»СЏ РєР»РёРµРЅС‚Р°
      operationId: getRecommendations
      tags:
        - recommendation
      parameters:
        - name: user_id
          in: path
          required: true
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїРѕР»СЊР·РѕРІР°С‚РµР»СЏ РІ С„РѕСЂРјР°С‚Рµ UUID
          schema:
            type: string
            format: uuid
          example: cd515076-5d8a-44be-930e-8d4fcb79f42d
      responses:
        '200':
          description: РЎРїРёСЃРѕРє СЂРµРєРѕРјРµРЅРґР°С†РёР№; РїСѓСЃС‚РѕР№ РјР°СЃСЃРёРІ, РµСЃР»Рё РЅРё РѕРґРЅРѕ РїСЂР°РІРёР»Рѕ РЅРµ РІС‹РїРѕР»РЅРµРЅРѕ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecommendationResponse'
              examples:
                withRecommendations:
                  summary: РљР»РёРµРЅС‚ РїРѕРґС…РѕРґРёС‚ РїРѕРґ РїСЂР°РІРёР»Рѕ
                  value:
                    user_id: cd515076-5d8a-44be-930e-8d4fcb79f42d
                    recommendations:
                      - name: Invest 500
                        id: 147f6a0f-3b91-413b-ab99-87f081d60d5a
                        text: РћС‚РєСЂРѕР№С‚Рµ СЃРІРѕР№ РїСѓС‚СЊ Рє СѓСЃРїРµС…Сѓ
                empty:
                  summary: Р РµРєРѕРјРµРЅРґР°С†РёР№ РЅРµС‚
                  value:
                    user_id: 00000000-0000-0000-0000-000000000004
                    recommendations: []
        '400':
          description: user_id РЅРµ СЏРІР»СЏРµС‚СЃСЏ РєРѕСЂСЂРµРєС‚РЅС‹Рј UUID
  /rule:
    post:
      summary: РЎРѕР·РґР°С‚СЊ РґРёРЅР°РјРёС‡РµСЃРєРѕРµ РїСЂР°РІРёР»Рѕ СЂРµРєРѕРјРµРЅРґР°С†РёРё
      operationId: createRule
      tags:
        - rule
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DynamicRuleRequest'
            example:
              product_name: РџСЂРѕСЃС‚РѕР№ РєСЂРµРґРёС‚
              product_id: ab138afb-f3ba-4a93-b74f-0fcee86d447f
              product_text: РўРµРєСЃС‚ СЂРµРєРѕРјРµРЅРґР°С†РёРё
              rule:
                - query: USER_OF
                  arguments:
                    - CREDIT
                  negate: true
                - query: TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
                  arguments:
                    - DEBIT
                    - '>'
                  negate: false
                - query: TRANSACTION_SUM_COMPARE
                  arguments:
                    - DEBIT
                    - DEPOSIT
                    - '>'
                    - '100000'
                  negate: false
      responses:
        '200':
          description: РџСЂР°РІРёР»Рѕ СЃРѕС…СЂР°РЅРµРЅРѕ, РІ РѕС‚РІРµС‚Рµ С‚Рѕ Р¶Рµ РїСЂР°РІРёР»Рѕ СЃ РїСЂРёСЃРІРѕРµРЅРЅС‹Рј id
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DynamicRule'
        '400':
          description: РќРµРєРѕСЂСЂРµРєС‚РЅРѕРµ С‚РµР»Рѕ Р·Р°РїСЂРѕСЃР°
    get:
      summary: РџРѕР»СѓС‡РёС‚СЊ СЃРїРёСЃРѕРє РІСЃРµС… РґРёРЅР°РјРёС‡РµСЃРєРёС… РїСЂР°РІРёР»
      operationId: getAllRules
      tags:
        - rule
      responses:
        '200':
          description: Р’СЃРµ РїСЂР°РІРёР»Р° РІ РїРѕР»Рµ data
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DynamicRuleList'
  /rule/{id}:
    delete:
      summary: РЈРґР°Р»РёС‚СЊ РґРёРЅР°РјРёС‡РµСЃРєРѕРµ РїСЂР°РІРёР»Рѕ
      operationId: deleteRule
      tags:
        - rule
      parameters:
        - name: id
          in: path
          required: true
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїСЂР°РІРёР»Р°; РµСЃР»Рё РїСЂР°РІРёР»Р° СЃ С‚Р°РєРёРј id РЅРµС‚, РёС‰РµС‚СЃСЏ РїСЂР°РІРёР»Рѕ СЃ С‚Р°РєРёРј product_id
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: РџСЂР°РІРёР»Рѕ СѓРґР°Р»РµРЅРѕ
        '404':
          description: РџСЂР°РІРёР»Рѕ РЅРµ РЅР°Р№РґРµРЅРѕ
  /rule/stats:
    get:
      summary: РЎС‚Р°С‚РёСЃС‚РёРєР° СЃСЂР°Р±Р°С‚С‹РІР°РЅРёР№ РІСЃРµС… РґРёРЅР°РјРёС‡РµСЃРєРёС… РїСЂР°РІРёР»
      operationId: getRuleStats
      tags:
        - rule
      responses:
        '200':
          description: Р’СЃРµ РїСЂР°РІРёР»Р° СЃРѕ СЃС‡С‘С‚С‡РёРєР°РјРё; РїСЂР°РІРёР»Р° Р±РµР· СЃСЂР°Р±Р°С‚С‹РІР°РЅРёР№ РёРјРµСЋС‚ count = 0
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RuleStats'
  /management/clear-caches:
    post:
      summary: РћС‡РёСЃС‚РёС‚СЊ РєРµС€Рё СЂРµРєРѕРјРµРЅРґР°С†РёР№
      operationId: clearCaches
      tags:
        - management
      responses:
        '200':
          description: РљРµС€Рё РѕС‡РёС‰РµРЅС‹, СЃР»РµРґСѓСЋС‰РёРµ Р·Р°РїСЂРѕСЃС‹ РїРѕР№РґСѓС‚ РІ Р±Р°Р·Сѓ
  /management/info:
    get:
      summary: РРЅС„РѕСЂРјР°С†РёСЏ Рѕ СЃРµСЂРІРёСЃРµ
      operationId: getServiceInfo
      tags:
        - management
      responses:
        '200':
          description: РРјСЏ Рё РІРµСЂСЃРёСЏ СЃРµСЂРІРёСЃР° РёР· pom.xml
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ServiceInfo'
components:
  schemas:
    RuleStats:
      type: object
      required:
        - stats
      properties:
        stats:
          type: array
          items:
            $ref: '#/components/schemas/RuleStatistic'
    RuleStatistic:
      type: object
      required:
        - rule_id
        - count
      properties:
        rule_id:
          type: string
          format: uuid
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїСЂР°РІРёР»Р°
        count:
          type: string
          description: Р§РёСЃР»Рѕ СЃСЂР°Р±Р°С‚С‹РІР°РЅРёР№ РїСЂР°РІРёР»Р°
          example: '3'
    ServiceInfo:
      type: object
      required:
        - name
        - version
      properties:
        name:
          type: string
          description: ArtifactId СЃРµСЂРІРёСЃР° РёР· pom.xml
          example: recommendation-service
        version:
          type: string
          description: Version СЃРµСЂРІРёСЃР° РёР· pom.xml
          example: 0.1.0-SNAPSHOT

    RecommendationResponse:
      type: object
      required:
        - user_id
        - recommendations
      properties:
        user_id:
          type: string
          format: uuid
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїРѕР»СЊР·РѕРІР°С‚РµР»СЏ РёР· Р·Р°РїСЂРѕСЃР°
        recommendations:
          type: array
          description: Р РµРєРѕРјРµРЅРґРѕРІР°РЅРЅС‹Рµ РїСЂРѕРґСѓРєС‚С‹; РїСѓСЃС‚РѕР№ РјР°СЃСЃРёРІ, РµСЃР»Рё СЂРµРєРѕРјРµРЅРґР°С†РёР№ РЅРµС‚
          items:
            $ref: '#/components/schemas/RecommendationDto'
    RecommendationDto:
      type: object
      required:
        - name
        - id
        - text
      properties:
        name:
          type: string
          description: РРјСЏ РїСЂРѕРґСѓРєС‚Р°
          example: Invest 500
        id:
          type: string
          format: uuid
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїСЂРѕРґСѓРєС‚Р°
          example: 147f6a0f-3b91-413b-ab99-87f081d60d5a
        text:
          type: string
          description: РўРµРєСЃС‚ СЂРµРєРѕРјРµРЅРґР°С†РёРё
    DynamicRuleRequest:
      type: object
      required:
        - product_name
        - product_id
        - product_text
        - rule
      properties:
        product_name:
          type: string
          description: РРјСЏ СЂРµРєРѕРјРµРЅРґСѓРµРјРѕРіРѕ РїСЂРѕРґСѓРєС‚Р°
        product_id:
          type: string
          format: uuid
          description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ СЂРµРєРѕРјРµРЅРґСѓРµРјРѕРіРѕ РїСЂРѕРґСѓРєС‚Р°
        product_text:
          type: string
          description: РўРµРєСЃС‚ СЂРµРєРѕРјРµРЅРґР°С†РёРё
        rule:
          type: array
          description: Р—Р°РїСЂРѕСЃС‹ РїСЂР°РІРёР»Р°; РїСЂР°РІРёР»Рѕ РІС‹РїРѕР»РЅРµРЅРѕ, РєРѕРіРґР° РІСЃРµ Р·Р°РїСЂРѕСЃС‹ РІРµСЂРЅСѓР»Рё true
          items:
            $ref: '#/components/schemas/DynamicRuleQuery'
    DynamicRule:
      allOf:
        - $ref: '#/components/schemas/DynamicRuleRequest'
        - type: object
          required:
            - id
          properties:
            id:
              type: string
              format: uuid
              description: РРґРµРЅС‚РёС„РёРєР°С‚РѕСЂ РїСЂР°РІРёР»Р°, РїСЂРёСЃРІРѕРµРЅРЅС‹Р№ РїСЂРё СЃРѕС…СЂР°РЅРµРЅРёРё
    DynamicRuleList:
      type: object
      required:
        - data
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/DynamicRule'
    DynamicRuleQuery:
      type: object
      required:
        - query
        - arguments
        - negate
      properties:
        query:
          type: string
          description: РўРёРї Р·Р°РїСЂРѕСЃР°
          enum:
            - USER_OF
            - ACTIVE_USER_OF
            - TRANSACTION_SUM_COMPARE
            - TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
        arguments:
          type: array
          description: |
            РђСЂРіСѓРјРµРЅС‚С‹ Р·Р°РїСЂРѕСЃР°:
              * USER_OF, ACTIVE_USER_OF вЂ” С‚РёРї РїСЂРѕРґСѓРєС‚Р°;
              * TRANSACTION_SUM_COMPARE вЂ” С‚РёРї РїСЂРѕРґСѓРєС‚Р°, С‚РёРї С‚СЂР°РЅР·Р°РєС†РёРё, РѕРїРµСЂР°С†РёСЏ СЃСЂР°РІРЅРµРЅРёСЏ, РєРѕРЅСЃС‚Р°РЅС‚Р°;
              * TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW вЂ” С‚РёРї РїСЂРѕРґСѓРєС‚Р°, РѕРїРµСЂР°С†РёСЏ СЃСЂР°РІРЅРµРЅРёСЏ.
          items:
            type: string
        negate:
          type: boolean
          description: РРЅРІРµСЂС‚РёСЂРѕРІР°С‚СЊ СЂРµР·СѓР»СЊС‚Р°С‚ Р·Р°РїСЂРѕСЃР°

```
