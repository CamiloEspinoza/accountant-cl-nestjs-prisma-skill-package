# Prisma Modeling Guidelines — contabilidad (NestJS)

## Objetivo
Buenas prácticas para modelar un sistema contable en Prisma ORM.

## 1) Dinero y decimales
- En Prisma usa `Decimal` (DB: `numeric/decimal`)
- En DTOs HTTP usar strings
- Evitar `Float`/`number` para montos
- Definir precisión consistente (ej. 18,2 o 18,6 según necesidad)

## 2) IDs y correlativos
- Usar `String @id @default(cuid())` o `uuid()`
- Correlativos contables (`entryNumber`) deben ser campo aparte con `@@unique([companyId, entryNumber])`

## 3) Estados y enums
Usar enums para:
- account type
- journal status
- period status
- source type
- tax kind (si conviene)

## 4) Auditoría
Agregar:
- `createdAt`, `updatedAt`
- `createdBy`, `updatedBy` si aplica
- `AuditLog` separado para eventos críticos (post/reverse/reopen)

## 5) Integridad y restricciones
Definir índices para consultas reales:
- `JournalEntry(companyId, entryDate, status)`
- `JournalEntryLine(entryId, accountId)`
- `DteDocument(companyId, dteType, issueDate)`
- `TaxTransaction(companyId, periodId, taxCodeId)`

## 6) Transacciones
Posteo contable siempre con `prisma.$transaction`.
Flujo sugerido:
1. Validar periodo y cuentas
2. Crear entry (draft/validated)
3. Crear líneas
4. Validar cuadratura
5. Marcar posted
6. Registrar audit log

## 7) Reportes pesados
Usar SQL (`$queryRaw`) para:
- trial balance
- mayor con saldos acumulados
- resúmenes de IVA
Prisma sigue siendo ideal para CRUD/transaccional.
