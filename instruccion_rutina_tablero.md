Agregá a la rutina diaria "Cubells: asiento de ventas, cobranzas y Excel de control diario desde Drive" este paso, entre el 3 (Excel) y el 4 (planilla de vencimientos), y en el mail del paso 5 sumá una línea sobre el tablero:

3b) Tablero: actualizá el tablero "Cobranzas y cashflow · Cubells SA" (Artifact tipo Data, url https://claude.ai/artifact/1iJt2WU4AE3isJzJDBZXHz) con el Excel ya recalculado del paso 3 (o el actual de Drive si hoy no hubo cambios).
a) Leé el artifact (Artifact action "read") y con ArtifactData "get" datasets/facturas y datasets/recibos (anotá version y source.url).
b) Corré con python3 -I el script de abajo, guardado en un directorio aparte del xlsx: `extract.py <xlsx recalculado> <dir salida>`.
c) Control: los totales que imprime tienen que coincidir (±$1) con la fila "TOTAL TODAS LAS OBRAS" del Resumen (col F facturado UYU, M saldo UYU, R facturado USD, Y saldo USD). Si no cuadran, NO publiques y avisalo en el mail.
d) Si facturas.json o recibos.json difieren del asset publicado (leelo con Artifact action "read", path = id después de "/_blob/" en source.url), subí solo los que cambiaron como asset (Artifact, url del tablero, asset: true, un file_path por llamada) y con ArtifactData "batch" hacé un "update" por dataset que cambió, con if_version: {"source": {"url": "<nueva /_blob/...>"}, "updated": {"at": "<hoy AAAA-MM-DD>", "by": "Rutina diaria: Excel de control (modificado <modifiedTime>)"}}. No toques files/*, dash/*, datasets/movs ni datasets/planilla; no borres assets.

En el mail del paso 5 agregá una línea: "Tablero actualizado", "Tablero sin cambios" o el motivo por el que no se publicó, con el link https://claude.ai/artifact/1iJt2WU4AE3isJzJDBZXHz.

```python
import openpyxl, json, datetime, sys, os
wb=openpyxl.load_workbook(sys.argv[1],data_only=True); out=sys.argv[2]
skip={'Resumen','Recibos','Notas de crédito'}
d=lambda v: v.strftime('%Y-%m-%d') if isinstance(v,datetime.datetime) else None
r2=lambda x: round(float(x or 0),2)
obras=[(r[0],r[1],r[2]) for r in wb['Resumen'].iter_rows(min_row=5,values_only=True) if r[0] and r[0] in wb.sheetnames and r[0] not in skip]
F=[]
for tab,obra,cli in obras:
    hdr=None
    for row in wb[tab].iter_rows(values_only=True):
        if hdr is None:
            if row[0]=='N° Factura': hdr=[str(h or '') for h in row]
            continue
        if not row[0]: break
        if str(row[0]).startswith('TOTAL'): continue
        g=lambda p: next((row[i] for i,h in enumerate(hdr) if h.startswith(p)),None)
        mon=g('Moneda de la factura') or 'UYU'
        cob=g('Total cobrado') or 0
        if mon=='USD' and not cob: cob=g('Cobrado en USD') or 0
        F.append({'factura':str(row[0]),'fecha':d(row[1]),'mes':(d(row[1]) or '')[:7],'obra':obra,'cliente':cli,'moneda':mon,'concepto':row[2],
          'neto':r2(g('Neto (sin IVA)')),'iva':r2(g('IVA')),'total':r2(g('Total facturado')),'retencion':r2(g('Retención')),'a_cobrar':r2(g('A cobrar')),
          'cobrado_efectivo':r2(g('Cobrado Efectivo')),'cobrado_certificado':r2(g('Cobrado Certificado')),'cobrado_canje':r2(g('Cobrado Canje')),
          'cobrado':r2(cob),'saldo':r2(g('Saldo pendiente')),'estado':g('Estado'),'causa':g('Causa')})
R=[{'recibo':r[0],'fecha':d(r[1]),'mes':d(r[1])[:7],'cliente':r[2],'referencia':str(r[3]),'moneda':r[4],'monto':r2(r[5]),'obra':r[6],'estado':r[7],'forma':r[8]}
   for r in wb['Recibos'].iter_rows(min_row=4,values_only=True) if r[0] and isinstance(r[1],datetime.datetime)]
for n,a in [('facturas',F),('recibos',R)]:
    open(os.path.join(out,n+'.json'),'w').write('[\n'+',\n'.join(json.dumps(x,ensure_ascii=False,default=str) for x in a)+'\n]')
tot=lambda m,k: round(sum(f[k] for f in F if f['moneda']==m),2)
print(len(F),'facturas',len(R),'recibos | UYU facturado',tot('UYU','total'),'saldo',tot('UYU','saldo'),'| USD facturado',tot('USD','total'),'saldo',tot('USD','saldo'),'| último recibo',max(r['fecha'] for r in R))
```
