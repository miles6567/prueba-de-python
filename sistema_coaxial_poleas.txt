;;; ================================================================
;;; SISTEMA COAXIAL — PLANOS DE CONSTRUCCION
;;; Gallego Engineering · 2026
;;; ================================================================
;;; Plano: GE-001
;;; Descripcion: Poleas coaxiales — Leva (CAM) P1 + Circular P2
;;; Material P1: Plywood 18mm (5 capas laminadas)
;;; Material P2: Plywood 18mm
;;; Eje: AISI 4140 — Tratamiento termico HRC 28-32
;;; Cable: Acero 7x7 — Diametro 4mm
;;; Rodamientos: 6002-2RS (x2 en P1)
;;; ----------------------------------------------------------------
;;; PARAMETROS DE DISENO (extraidos de la interfaz de calculo):
;;;
;;;   POLEA 1 — LEVA (CAM)
;;;     r_max         = 65  mm   (radio pico)
;;;     r_min         = 22  mm   (radio minimo / escotadura)
;;;     Prof.escot.   = 17  mm   (profundidad escotadura)
;;;     Ancho leva    = 30  mm
;;;     Let-off       = 70  %
;;;     Carrera total = 130 cm
;;;
;;;   POLEA 2 — CIRCULAR (COAXIAL)
;;;     Radio P2      = 35  mm
;;;     Contrapeso F2 = 14  kg
;;;     Ancho P2      = 18  mm
;;;
;;;   EJE Y CABLE
;;;     Diametro eje  = 17  mm
;;;     Diametro cab. =  4  mm
;;;
;;;   RESULTADOS DEL SISTEMA
;;;     F1 max        = 217.3 N  (22.15 kg) @ r_min=22.1mm
;;;     F2            = 137.3 N
;;;     T equilibrio  =   4.807 N·m
;;;     FS Cable (7x7) = 2.2  — LIMITE
;;;     FS Eje (4140)  = 4.2  — SEGURO
;;;     FS Madera      = 5.1  — SEGURO
;;;     T max eje      = 18.93 N·m
;;; ================================================================
;;; USO:
;;;   1. Cargar en AutoCAD: APPLOAD > seleccionar este archivo
;;;   2. En la linea de comandos escribir: POLEAS
;;;   3. El plano se genera en el espacio modelo en mm (1:1)
;;;   4. Para imprimir: PLOT con escala 1:2 en papel A1 (841x594mm)
;;; ================================================================

;; ----------------------------------------------------------------
;; FUNCION PRINCIPAL
;; ----------------------------------------------------------------
(defun c:POLEAS ( /
  ;; Parametros geometricos
  rmax rmin notch ancho1 r2 f2kg ancho2 deje dcable carrera letoff
  ;; Resultados calculados
  F2n F1max rMinActual Teq
  ;; Posiciones de vistas en el plano
  vf_cx vf_cy vl_cx vl_cy
  ;; Estado guardado
  old_layer old_osmode old_cmdecho old_dimscale
  old_dimtxt old_dimasz old_dimexo old_dimdli old_dimclrd
)

;; ── Guardar estado del sistema ────────────────────────────────
(setq old_layer   (getvar "CLAYER")
      old_osmode  (getvar "OSMODE")
      old_cmdecho (getvar "CMDECHO")
      old_dimscale (getvar "DIMSCALE")
)
(setvar "OSMODE"  0)
(setvar "CMDECHO" 0)

;; ================================================================
;; SECCION 1: PARAMETROS DE DISENO
;; ================================================================
(setq
  rmax    65.0     ; mm — radio pico leva
  rmin    22.0     ; mm — radio minimo leva
  notch   17.0     ; mm — profundidad escotadura
  ancho1  30.0     ; mm — ancho polea 1
  r2      35.0     ; mm — radio polea 2
  f2kg    14.0     ; kg — masa contrapeso
  ancho2  18.0     ; mm — ancho polea 2
  deje    17.0     ; mm — diametro eje
  dcable   4.0     ; mm — diametro cable
  carrera 1300.0   ; mm — carrera total
  letoff  70.0     ; %  — let-off
)

;; Resultados calculados
(setq
  F2n        (* f2kg 9.81)
  rMinActual (GE:cam-r rmax rmin notch 270.0)
  F1max      (* F2n r2 (/ 1.0 rMinActual))
  Teq        (* F2n (/ r2 1000.0))
)

;; Posiciones de cada vista (centro en mm)
(setq
  vf_cx 200.0   vf_cy 430.0   ; Vista frontal
  vl_cx 200.0   vl_cy 175.0   ; Vista lateral (seccion A-A)
  vd_cx 500.0   vd_cy 430.0   ; Detalle eje y cable
  tbl_x 430.0   tbl_y 560.0   ; Tabla r_cam(theta)
  fs_x  590.0   fs_y  175.0   ; Tabla factores de seguridad
)

;; ================================================================
;; SECCION 2: CAPAS
;; ================================================================
(GE:make-layers)

;; ================================================================
;; SECCION 3: CONFIGURACION DE UNIDADES Y LIMITES
;; ================================================================
(command "._UNITS" 2 4 1 4 0 "N")
(command "._LIMITS" "0,0" "841,594")
(setvar "DIMSCALE"  1.0)
(setvar "DIMTXT"    2.8)
(setvar "DIMASZ"    2.2)
(setvar "DIMEXO"    1.5)
(setvar "DIMDLI"    7.0)
(setvar "DIMCLRD"   3)    ; color 3 = verde para dimensiones
(setvar "DIMCLRT"   2)    ; color 2 = amarillo para texto dim
(setvar "DIMLWD"   -3)    ; lineweight por capa
(setvar "DIMTAD"    1)    ; texto sobre linea dim

;; ================================================================
;; SECCION 4: CAJETIN (titulo, antes de vistas)
;; ================================================================
(GE:draw-cajetin F1max F2n Teq rMinActual)

;; ================================================================
;; SECCION 5: VISTA FRONTAL — Poleas coaxiales P1+P2 superpuestas
;; ================================================================
(GE:draw-frontal vf_cx vf_cy rmax rmin notch r2 deje)
(GE:dim-frontal  vf_cx vf_cy rmax rmin r2 deje)

;; ================================================================
;; SECCION 6: VISTA LATERAL — Seccion A-A
;; ================================================================
(GE:draw-lateral vl_cx vl_cy ancho1 ancho2 rmax r2 deje)
(GE:dim-lateral  vl_cx vl_cy ancho1 ancho2 rmax r2 deje)

;; ================================================================
;; SECCION 7: DETALLE EJE (seccion transversal)
;; ================================================================
(GE:draw-eje-detail vd_cx (+ vd_cy 60.0) deje)

;; ================================================================
;; SECCION 8: DETALLE CABLE (seccion transversal)
;; ================================================================
(GE:draw-cable-detail vd_cx (- vd_cy 30.0) dcable)

;; ================================================================
;; SECCION 9: DETALLE RANURA / ESCOTADURA (ampliada 5:1)
;; ================================================================
(GE:draw-notch-detail 520.0 310.0 rmin notch 5.0)

;; ================================================================
;; SECCION 10: TABLA r_cam(theta) cada 20°
;; ================================================================
(GE:draw-table tbl_x tbl_y rmax rmin notch r2 F2n)

;; ================================================================
;; SECCION 11: TABLA FACTORES DE SEGURIDAD
;; ================================================================
(GE:draw-fs-table fs_x fs_y F1max F2n deje dcable ancho1 rmax rmin)

;; ================================================================
;; SECCION 12: PERFIL LEVA PARAMETRICO (nota de construccion)
;; ================================================================
(GE:draw-cam-profile-note 430.0 100.0)

;; ── Separador entre vista frontal y lateral ────────────────
(setvar "CLAYER" "GE-EJE")
(command "._LINE" (list 25.0 290.0) (list 390.0 290.0) "")
(GE:text 207.0 286.0 2.5 "SECCION A-A" "GE-TEXTO")

;; ── Indicadores de seccion A-A ────────────────────────────
(GE:text (- vl_cx 110.0) (+ vl_cy (/ (* rmax 2.0) 2.0) 12.0)
         4.0 "A" "GE-CONTORNO")
(GE:text (+ vl_cx 110.0) (+ vl_cy (/ (* rmax 2.0) 2.0) 12.0)
         4.0 "A" "GE-CONTORNO")

;; ── ZOOM extents ─────────────────────────────────────────
(command "._ZOOM" "E")

;; ── Restaurar estado ─────────────────────────────────────
(setvar "CLAYER"   old_layer)
(setvar "OSMODE"   old_osmode)
(setvar "CMDECHO"  old_cmdecho)
(setvar "DIMSCALE" old_dimscale)

(princ (strcat
  "\n================================================================"
  "\n  PLANOS SISTEMA COAXIAL — GE-001 generados correctamente"
  "\n  Gallego Engineering 2026"
  "\n----------------------------------------------------------------"
  "\n  F1 max  = " (rtos F1max 2 1) " N  (" (rtos (/ F1max 9.81) 2 2) " kg)"
  "\n  F2      = " (rtos F2n  2 1) " N  (contrapeso " (rtos f2kg 2 0) " kg)"
  "\n  T equil.= " (rtos Teq  2 3) " N*m"
  "\n  r min   = " (rtos rMinActual 2 1) " mm  (@ 270 deg)"
  "\n================================================================"
  "\n  Para imprimir: PLOT > A1 apaisado > escala 1:2"
  "\n================================================================\n"
))
(princ)
)


;; ================================================================
;; FUNCIONES AUXILIARES
;; ================================================================

;; ── Perfil de la leva (CAM) ─────────────────────────────────
;; Identico al modelo JavaScript del simulador HTML
(defun GE:cam-r (rmax rmin notch theta_deg /
  t_norm rad a b ecc baseR nC nW dN nF cC cW dC cF r_final)

  (setq t_norm (rem (+ (rem theta_deg 360.0) 360.0) 360.0)
        rad     (* t_norm (/ pi 180.0))
        a       rmax
        b       (* rmax 0.72)
        ecc     (* rmin 0.55)
        ;; Elipse base + excentricidad
        baseR   (+ (/ (* a b)
                      (sqrt (+ (expt (* b (cos rad)) 2.0)
                               (expt (* a (sin rad)) 2.0))))
                   (* ecc (cos rad)))
        ;; Escotadura (notch) centrada en 270°, amplitud ±80°
        nC 270.0  nW 80.0
        dN (abs (- (rem (+ (- t_norm nC) 180.0 360.0) 360.0) 180.0))
        nF (if (< dN nW)
               (expt (cos (* (/ dN nW) (* pi 0.5))) 2.0)
               0.0)
        ;; Protuberancia de cable centrada en 110°, amplitud ±35°
        cC 110.0  cW 35.0
        dC (abs (- (rem (+ (- t_norm cC) 180.0 360.0) 360.0) 180.0))
        cF (if (< dC cW)
               (expt (cos (* (/ dC cW) (* pi 0.5))) 1.5)
               0.0)
        r_final (max rmin
                     (+ baseR
                        (- (* nF notch 1.4))
                        (* cF rmin 0.18)))
  )
  r_final
)

;; ── Crear capas ──────────────────────────────────────────────
(defun GE:make-layers ( / layers)
  (setq layers
    '(("GE-CONTORNO" "7"  "Continuous" 0.35)   ; blanco/negro — perfil principal
      ("GE-EJE"      "1"  "CENTER"     0.18)   ; rojo — lineas de eje
      ("GE-ACOTADO"  "3"  "Continuous" 0.18)   ; verde — dimensiones
      ("GE-TEXTO"    "2"  "Continuous" 0.18)   ; amarillo — textos
      ("GE-RAYADO"   "8"  "Continuous" 0.13)   ; gris — sombrado
      ("GE-OCULTO"   "8"  "DASHED"     0.18)   ; gris — lineas ocultas
      ("GE-TITULO"   "4"  "Continuous" 0.50)   ; cian — cajetin y marcos
      ("GE-LEVA"     "7"  "Continuous" 0.50)   ; blanco — perfil leva (grueso)
      ("GE-NOTA"     "6"  "Continuous" 0.18)   ; magenta — notas tecnicas
    )
  )
  (foreach lay layers
    (command "._LAYER"
             "N"  (car lay)
             "C"  (cadr lay) (car lay)
             "L"  (caddr lay) (car lay)
             ""
    )
  )
)

;; ── Primitivas basicas ───────────────────────────────────────
(defun GE:circle (cx cy r layer)
  (setvar "CLAYER" layer)
  (command "._CIRCLE" (list cx cy 0.0) r)
)

(defun GE:line (x1 y1 x2 y2 layer)
  (setvar "CLAYER" layer)
  (command "._LINE" (list x1 y1 0.0) (list x2 y2 0.0) "")
)

(defun GE:rect (x1 y1 x2 y2 layer)
  (setvar "CLAYER" layer)
  (command "._RECTANG" (list x1 y1 0.0) (list x2 y2 0.0))
)

(defun GE:text (x y h txt layer)
  (setvar "CLAYER" layer)
  (command "._TEXT" "_J" "_MC" (list x y 0.0) h 0.0 txt)
)

(defun GE:text-left (x y h txt layer)
  (setvar "CLAYER" layer)
  (command "._TEXT" "_J" "_ML" (list x y 0.0) h 0.0 txt)
)

(defun GE:hatch (pattern angle scale pick_pt layer)
  (setvar "CLAYER" layer)
  (command "._BHATCH" "_P" pattern angle scale pick_pt "")
)

(defun GE:dim-linear (p1x p1y p2x p2y dlx dly layer)
  (setvar "CLAYER" layer)
  (command "._DIMLINEAR"
           (list p1x p1y 0.0)
           (list p2x p2y 0.0)
           (list dlx dly 0.0))
)

(defun GE:dim-diameter (cx cy r txt layer)
  (setvar "CLAYER" layer)
  (command "._DIMDIAMETER"
           (list (+ cx r) cy 0.0)
           (list dlx dly 0.0))
)

(defun GE:leader (x1 y1 x2 y2 txt layer)
  (setvar "CLAYER" layer)
  (command "._LEADER"
           (list x1 y1 0.0)
           (list x2 y2 0.0)
           ""
           txt
           "")
)

;; ── Dibujar polilinea cerrada (perfil leva) ──────────────────
(defun GE:draw-closed-pline (pts layer)
  (setvar "CLAYER" layer)
  (command "._PLINE")
  (foreach pt pts (command pt))
  (command "_C")
)

;; ── Generar lista de puntos del perfil de la leva ────────────
(defun GE:cam-points (cx cy rmax rmin notch N_steps /
  i theta rad r px py pts)
  (setq pts '())
  (setq i 0)
  (while (< i N_steps)
    (setq theta (float (* i (/ 360.0 N_steps)))
          r     (GE:cam-r rmax rmin notch theta)
          rad   (* theta (/ pi 180.0))
          px    (+ cx (* r (cos rad)))
          py    (+ cy (* r (sin rad))))
    (setq pts (append pts (list (list px py 0.0))))
    (setq i (1+ i))
  )
  pts
)


;; ================================================================
;; VISTA FRONTAL
;; ================================================================
(defun GE:draw-frontal (cx cy rmax rmin notch r2 deje /
  pts groove_pts N i theta rad r rg px py)

  ;; ── Polea 2 — circular (capa trasera, linea de paso) ──────
  (GE:circle cx cy r2 "GE-CONTORNO")
  ;; Ranura de cable P2
  (GE:circle cx cy (- r2 4.0) "GE-OCULTO")
  ;; Linea de referencia radio
  (GE:circle cx cy r2 "GE-EJE")

  ;; ── Polea 1 — Leva, perfil externo ────────────────────────
  ;; 720 puntos para suavidad
  (setq pts (GE:cam-points cx cy rmax rmin notch 720))
  (GE:draw-closed-pline pts "GE-LEVA")

  ;; Ranura de cable P1 (groove interior, offset -5mm del perfil)
  (setq groove_pts '())
  (setq i 0)
  (while (< i 720)
    (setq theta (float (* i (/ 360.0 720)))
          rg    (max (+ rmin 1.0) (- (GE:cam-r rmax rmin notch theta) 5.0))
          rad   (* theta (/ pi 180.0))
          px    (+ cx (* rg (cos rad)))
          py    (+ cy (* rg (sin rad))))
    (setq groove_pts (append groove_pts (list (list px py 0.0))))
    (setq i (1+ i))
  )
  (setvar "CLAYER" "GE-OCULTO")
  (command "._PLINE")
  (foreach pt groove_pts (command pt))
  (command "_C")

  ;; ── Eje central ───────────────────────────────────────────
  (GE:circle cx cy (/ deje 2.0) "GE-CONTORNO")
  ;; Circulo de referencia rodamiento
  (GE:circle cx cy 16.0 "GE-OCULTO")

  ;; ── Lineas de centro ──────────────────────────────────────
  (setq ext (+ rmax 20.0))
  (GE:line (- cx ext) cy (+ cx ext) cy "GE-EJE")
  (GE:line cx (- cy ext) cx (+ cy ext) "GE-EJE")
  ;; Diagonal 45°
  (setq diag (* ext 0.707))
  (GE:line (- cx diag) (- cy diag) (+ cx diag) (+ cy diag) "GE-EJE")

  ;; ── Lineas radiales de referencia cada 30° ────────────────
  (setq i 0)
  (while (< i 360)
    (setq theta (float i)
          rad   (* theta (/ pi 180.0))
          r     (GE:cam-r rmax rmin notch theta))
    ;; Linea desde 70% del radio al perfil (no desde centro)
    (GE:line (+ cx (* r 0.72 (cos rad)))
             (+ cy (* r 0.72 (sin rad)))
             (+ cx (* r (cos rad)))
             (+ cy (* r (sin rad)))
             "GE-ACOTADO")
    (setq i (+ i 30))
  )

  ;; ── Lineas de radio maximo y minimo ───────────────────────
  ;; r_max a 0°
  (GE:line cx cy (+ cx rmax) cy "GE-ACOTADO")
  ;; r_min a 270°
  (GE:line cx cy cx (- cy rmin) "GE-ACOTADO")
  ;; r2 a 60°
  (setq ang60 (* 60.0 (/ pi 180.0)))
  (GE:line cx cy
           (+ cx (* r2 (cos ang60)))
           (+ cy (* r2 (sin ang60)))
           "GE-ACOTADO")

  ;; ── Arco de progreso (indicador de carrera) ───────────────
  (setvar "CLAYER" "GE-ACOTADO")
  (command "._ARC"
           "_C" (list cx cy 0.0)
           (list (+ cx (+ rmax 14.0)) cy 0.0)
           (list cx (+ cy (+ rmax 14.0)) 0.0))

  ;; ── Etiquetas de radios ───────────────────────────────────
  ;; rmax
  (GE:text (+ cx (/ rmax 2.0)) (+ cy 4.5) 2.8
           (strcat "r_max=" (rtos rmax 2 0) " mm")
           "GE-TEXTO")
  ;; rmin
  (GE:text (+ cx 6.0) (- cy (/ rmin 2.0)) 2.8
           (strcat "r_min=" (rtos rmin 2 0) " mm")
           "GE-TEXTO")
  ;; r2
  (GE:text (+ cx (* r2 (cos ang60)) 5.0)
           (+ cy (* r2 (sin ang60)) 3.0)
           2.8
           (strcat "r2=" (rtos r2 2 0) " mm")
           "GE-TEXTO")
  ;; Eje
  (GE:text (+ cx (/ deje 2.0) 5.0)
           (+ cy 3.0)
           2.5
           (strcat "Eje O" (rtos deje 2 0) "mm")
           "GE-TEXTO")

  ;; ── Indicadores de angulos clave ──────────────────────────
  ;; 0° (referencia cable entrada)
  (GE:line (+ cx (GE:cam-r rmax rmin notch 0.0) 3.0) cy
           (+ cx (GE:cam-r rmax rmin notch 0.0) 20.0) (+ cy 8.0)
           "GE-NOTA")
  (GE:text (+ cx (GE:cam-r rmax rmin notch 0.0) 22.0) (+ cy 8.0)
           2.5 "0 deg — Ref.cable" "GE-NOTA")

  ;; 270° (escotadura/let-off)
  (setq r270 (GE:cam-r rmax rmin notch 270.0))
  (GE:line (+ cx 4.0) (- cy r270 2.0)
           (+ cx 28.0) (- cy r270 16.0)
           "GE-NOTA")
  (GE:text (+ cx 30.0) (- cy r270 16.0)
           2.5 (strcat "270 deg — Let-off " (rtos letoff 2 0) "%")
           "GE-NOTA")
  (GE:text (+ cx 30.0) (- cy r270 22.0)
           2.5 (strcat "Escot.=" (rtos notch 2 0) "mm")
           "GE-NOTA")

  ;; 110° (protuberancia cable)
  (setq r110  (GE:cam-r rmax rmin notch 110.0)
        ang110 (* 110.0 (/ pi 180.0)))
  (GE:line (+ cx (* r110 (cos ang110)) (* 3.0 (cos ang110)))
           (+ cy (* r110 (sin ang110)) (* 3.0 (sin ang110)))
           (+ cx (* (+ r110 22.0) (cos ang110)))
           (+ cy (* (+ r110 22.0) (sin ang110)))
           "GE-NOTA")
  (GE:text (+ cx (* (+ r110 26.0) (cos ang110)))
           (+ cy (* (+ r110 26.0) (sin ang110)))
           2.5 "110 deg — Bump" "GE-NOTA")

  ;; ── Titulo de la vista ────────────────────────────────────
  (GE:text cx (+ cy rmax 26.0) 4.5
           "VISTA FRONTAL — POLEAS COAXIALES P1+P2" "GE-TITULO")
  (GE:text cx (+ cy rmax 19.0) 3.0
           "Leva CAM (P1) sobre Circular (P2) — Coaxiales — Escala 1:1" "GE-TEXTO")
  (GE:text cx (+ cy rmax 14.0) 2.8
           (strcat "rmax=" (rtos rmax 2 0) "mm  rmin=" (rtos rmin 2 0)
                   "mm  r2=" (rtos r2 2 0) "mm  Escot=" (rtos notch 2 0) "mm")
           "GE-TEXTO")
)


;; ── Acotado vista frontal ─────────────────────────────────────
(defun GE:dim-frontal (cx cy rmax rmin r2 deje)
  (setvar "CLAYER" "GE-ACOTADO")
  ;; Diametro r_max (horizontal)
  (GE:dim-linear (- cx rmax) (- cy rmax 18.0)
                 (+ cx rmax) (- cy rmax 18.0)
                 cx           (- cy rmax 25.0)
                 "GE-ACOTADO")
  ;; Diametro r_min (vertical)
  (GE:dim-linear (- cx rmin 18.0) (- cy rmin)
                 (- cx rmin 18.0) (+ cy rmin)
                 (- cx rmin 25.0) cy
                 "GE-ACOTADO")
  ;; Diametro r2 (horizontal, por encima)
  (GE:dim-linear (- cx r2) (+ cy rmax 8.0)
                 (+ cx r2) (+ cy rmax 8.0)
                 cx         (+ cy rmax 13.0)
                 "GE-ACOTADO")
  ;; Diametro eje
  (GE:dim-linear (- cx (/ deje 2.0)) (+ cy rmax 4.0)
                 (+ cx (/ deje 2.0)) (+ cy rmax 4.0)
                 cx                   (+ cy rmax 7.0)
                 "GE-ACOTADO")
)


;; ================================================================
;; VISTA LATERAL (SECCION A-A)
;; ================================================================
(defun GE:draw-lateral (cx cy ancho1 ancho2 rmax r2 deje /
  gap totalW p2x p2w p2h p1x p1w p1h axW axX axY axH
  bOD bIR bW
  sep_x p2_cx p1_cx
)
  (setq gap    12.0
        p2w    ancho2            ; 18 mm
        p2h    (* r2 2.0)       ; 70 mm
        p1w    ancho1            ; 30 mm
        p1h    (* rmax 2.0)     ; 130 mm
        totalW (+ p2w gap p1w)
        p2x    (- cx (/ totalW 2.0))
        p1x    (+ p2x p2w gap)
        p2_cx  (+ p2x (/ p2w 2.0))
        p1_cx  (+ p1x (/ p1w 2.0))
  )

  ;; ── POLEA 2 — seccion rectangular ────────────────────────
  (GE:rect p2x (- cy (/ p2h 2.0))
           (+ p2x p2w) (+ cy (/ p2h 2.0))
           "GE-CONTORNO")
  ;; Hatch P2 (madera)
  (GE:hatch "ANSI31" 45 2.0
            (list (+ p2x 2.0) cy)
            "GE-RAYADO")
  ;; Ranura de cable P2 (tope)
  (GE:rect (- p2_cx 4.5) (- cy (/ p2h 2.0))
           (+ p2_cx 4.5) (- cy (/ p2h 2.0) -6.0)
           "GE-OCULTO")

  ;; ── POLEA 1 — seccion rectangular (leva) ─────────────────
  (GE:rect p1x (- cy (/ p1h 2.0))
           (+ p1x p1w) (+ cy (/ p1h 2.0))
           "GE-CONTORNO")
  ;; Hatch P1 (madera, diferente angulo para distinguir)
  (GE:hatch "ANSI31" -45 2.0
            (list (+ p1x 2.0) cy)
            "GE-RAYADO")
  ;; Ranura cable P1
  (GE:rect (- p1_cx 4.5) (- cy (/ p1h 2.0))
           (+ p1_cx 4.5) (+ (- cy (/ p1h 2.0)) 7.0)
           "GE-OCULTO")

  ;; ── EJE compartido ───────────────────────────────────────
  (setq axH  deje
        axW  (+ totalW 50.0)
        axX  (- cx (/ axW 2.0)))
  (GE:rect axX (- cy (/ axH 2.0))
           (+ axX axW) (+ cy (/ axH 2.0))
           "GE-CONTORNO")
  ;; Hatch eje (acero, lineas mas densas)
  (GE:hatch "ANSI31" 45 1.0
            (list (+ axX 2.0) cy)
            "GE-RAYADO")

  ;; ── RODAMIENTOS 6002-2RS (en P1, ambos lados) ────────────
  (setq bOD  16.0           ; radio exterior rodamiento
        bIR  (/ deje 2.0)   ; radio interior (= radio eje)
        bW    9.0)           ; ancho rodamiento
  ;; Rodamiento lado izquierdo P1
  (GE:rect p1x (- cy bOD) (+ p1x bW) (+ cy bOD) "GE-CONTORNO")
  (GE:rect p1x (- cy bIR) (+ p1x bW) (+ cy bIR) "GE-OCULTO")
  (GE:hatch "ANSI32" 0 1.5
            (list (+ p1x 1.0) (+ cy (+ bIR (/ (- bOD bIR) 2.0))))
            "GE-RAYADO")
  ;; Rodamiento lado derecho P1
  (GE:rect (- (+ p1x p1w) bW) (- cy bOD)
           (+ p1x p1w)         (+ cy bOD) "GE-CONTORNO")
  (GE:rect (- (+ p1x p1w) bW) (- cy bIR)
           (+ p1x p1w)         (+ cy bIR) "GE-OCULTO")
  (GE:hatch "ANSI32" 0 1.5
            (list (- (+ p1x p1w) 1.0) (+ cy (+ bIR (/ (- bOD bIR) 2.0))))
            "GE-RAYADO")

  ;; ── Linea de eje longitudinal ─────────────────────────────
  (GE:line (- axX 15.0) cy (+ axX axW 15.0) cy "GE-EJE")

  ;; ── Lineas de corte A-A ───────────────────────────────────
  (setq cut_y (+ cy (/ p1h 2.0) 8.0))
  (GE:line (- p2x 25.0) cut_y (+ p1x p1w 25.0) cut_y "GE-ACOTADO")

  ;; ── Indicador coaxial ─────────────────────────────────────
  (setq arr_y (- cy (/ p1h 2.0) 16.0))
  (GE:line p2_cx arr_y p1_cx arr_y "GE-EJE")
  (GE:text (/ (+ p2_cx p1_cx) 2.0) (- arr_y 5.0) 2.8
           "EJE COMPARTIDO — COAXIAL" "GE-TEXTO")

  ;; ── Gap / separacion entre poleas ────────────────────────
  (GE:text (+ p2x p2w (/ gap 2.0)) (+ cy 5.0) 2.5
           (strcat (rtos gap 2 0) "mm") "GE-NOTA")

  ;; ── Lineas de referencia de perfil en seccion ─────────────
  ;; Linea perfil maximo leva (altura p1h)
  (GE:line (- p1x 6.0) (- cy (/ p1h 2.0))
           (- p1x 6.0) (+ cy (/ p1h 2.0)) "GE-ACOTADO")
  ;; Linea perfil maximo P2 (altura p2h)
  (GE:line (+ p1x p1w 4.0) (- cy (/ p2h 2.0))
           (+ p1x p1w 4.0) (+ cy (/ p2h 2.0)) "GE-ACOTADO")

  ;; ── Etiquetas de vistas ───────────────────────────────────
  (GE:text p2_cx (+ cy (/ p2h 2.0) 10.0) 3.5
           "POLEA 2" "GE-TEXTO")
  (GE:text p2_cx (+ cy (/ p2h 2.0) 5.5) 2.8
           (strcat "Plywood 18mm — r2=" (rtos r2 2 0) "mm") "GE-TEXTO")

  (GE:text p1_cx (+ cy (/ p1h 2.0) 10.0) 3.5
           "POLEA 1 (LEVA)" "GE-TEXTO")
  (GE:text p1_cx (+ cy (/ p1h 2.0) 5.5) 2.8
           "Plywood 18mm — 5 capas" "GE-TEXTO")
  (GE:text p1_cx (+ cy (/ p1h 2.0) 1.5) 2.5
           (strcat "rmax=" (rtos rmax 2 0) " rmin=" (rtos rmin 2 0) " mm")
           "GE-TEXTO")

  (GE:text (+ axX (/ axW 2.0)) (+ cy (/ axH 2.0) 7.0) 2.8
           (strcat "EJE O" (rtos deje 2 0) "mm — AISI 4140") "GE-TEXTO")

  ;; Nota rodamientos
  (GE:text p1_cx (- cy bOD 8.0) 2.5
           "Rodamiento 6002-2RS (x2)" "GE-NOTA")

  ;; ── Titulo ───────────────────────────────────────────────
  (GE:text cx (- cy (/ p1h 2.0) 26.0) 4.0
           "SECCION A-A — VISTA LATERAL COAXIAL" "GE-TITULO")
  (GE:text cx (- cy (/ p1h 2.0) 20.0) 3.0
           "Escala 1:1 (mm) — Tolerancias generales ISO 2768-m" "GE-TEXTO")
)


;; ── Acotado vista lateral ─────────────────────────────────────
(defun GE:dim-lateral (cx cy ancho1 ancho2 rmax r2 deje /
  gap totalW p2x p1x p2_cx p1_cx p2h p1h axH axW axX)
  (setq gap    12.0
        p2h    (* r2 2.0)
        p1h    (* rmax 2.0)
        totalW (+ ancho2 gap ancho1)
        p2x    (- cx (/ totalW 2.0))
        p1x    (+ p2x ancho2 gap)
        p2_cx  (+ p2x (/ ancho2 2.0))
        p1_cx  (+ p1x (/ ancho1 2.0))
        axH    deje
        axW    (+ totalW 50.0)
        axX    (- cx (/ axW 2.0))
  )
  (setvar "CLAYER" "GE-ACOTADO")
  ;; Ancho P2
  (GE:dim-linear p2x    (+ cy (/ p2h 2.0) 14.0)
                 (+ p2x ancho2) (+ cy (/ p2h 2.0) 14.0)
                 p2_cx (+ cy (/ p2h 2.0) 20.0)
                 "GE-ACOTADO")
  ;; Ancho P1
  (GE:dim-linear p1x    (+ cy (/ p1h 2.0) 14.0)
                 (+ p1x ancho1) (+ cy (/ p1h 2.0) 14.0)
                 p1_cx (+ cy (/ p1h 2.0) 20.0)
                 "GE-ACOTADO")
  ;; Altura P1 (= diametro leva 2*rmax)
  (GE:dim-linear (- p1x 22.0) (- cy (/ p1h 2.0))
                 (- p1x 22.0) (+ cy (/ p1h 2.0))
                 (- p1x 30.0) cy
                 "GE-ACOTADO")
  ;; Altura P2 (= diametro circular 2*r2)
  (GE:dim-linear (+ p1x ancho1 14.0) (- cy (/ p2h 2.0))
                 (+ p1x ancho1 14.0) (+ cy (/ p2h 2.0))
                 (+ p1x ancho1 22.0) cy
                 "GE-ACOTADO")
  ;; Diametro eje
  (GE:dim-linear (+ axX axW 14.0) (- cy (/ axH 2.0))
                 (+ axX axW 14.0) (+ cy (/ axH 2.0))
                 (+ axX axW 22.0) cy
                 "GE-ACOTADO")
  ;; Ancho total
  (GE:dim-linear p2x    (+ cy (/ p1h 2.0) 28.0)
                 (+ p1x ancho1) (+ cy (/ p1h 2.0) 28.0)
                 cx    (+ cy (/ p1h 2.0) 35.0)
                 "GE-ACOTADO")
)


;; ================================================================
;; DETALLE EJE — Seccion transversal
;; ================================================================
(defun GE:draw-eje-detail (cx cy deje /
  r ext)
  (setq r   (/ deje 2.0)
        ext (+ r 15.0))
  ;; Circulo exterior
  (GE:circle cx cy r "GE-CONTORNO")
  ;; Lineas de centro
  (GE:line (- cx ext) cy (+ cx ext) cy "GE-EJE")
  (GE:line cx (- cy ext) cx (+ cy ext) "GE-EJE")
  ;; Hatch acero
  (GE:hatch "ANSI31" 45 1.2 (list cx cy) "GE-RAYADO")
  ;; Dimensiones
  (setvar "CLAYER" "GE-ACOTADO")
  (GE:dim-linear (- cx r) (- cy r 14.0)
                 (+ cx r) (- cy r 14.0)
                 cx       (- cy r 20.0)
                 "GE-ACOTADO")
  ;; Etiquetas
  (GE:text cx (+ cy r 10.0) 3.5
           (strcat "O" (rtos deje 2 0) " mm") "GE-TEXTO")
  (GE:text cx (+ cy r 5.5)  2.8 "AISI 4140 — HRC 28-32"   "GE-TEXTO")
  (GE:text cx (+ cy r 1.5)  2.5 "Ra 1.6 — Tolerancia h7"  "GE-TEXTO")
  (GE:text cx (+ cy r 16.0) 3.5 "DETALLE B — SECCION EJE"  "GE-TITULO")
  (GE:text cx (+ cy r 11.5) 2.8 "Escala 2:1"               "GE-TEXTO")
)


;; ================================================================
;; DETALLE CABLE — Seccion transversal 7x7
;; ================================================================
(defun GE:draw-cable-detail (cx cy dcable /
  r rc_strand i ang rad sx sy ext)
  (setq r         (/ dcable 2.0)
        rc_strand (* r 0.28)
        ext        (+ r 15.0))
  ;; Cable exterior
  (GE:circle cx cy r "GE-CONTORNO")
  ;; Alma central (1 hilo)
  (GE:circle cx cy (* r 0.30) "GE-OCULTO")
  ;; 6 hebras externas (aproximacion visual 7x7)
  (setq i 0)
  (while (< i 6)
    (setq ang (* i 60.0)
          rad (* ang (/ pi 180.0))
          sx  (+ cx (* (* r 0.67) (cos rad)))
          sy  (+ cy (* (* r 0.67) (sin rad))))
    (GE:circle sx sy rc_strand "GE-OCULTO")
    (setq i (1+ i))
  )
  ;; Lineas de centro
  (GE:line (- cx ext) cy (+ cx ext) cy "GE-EJE")
  (GE:line cx (- cy ext) cx (+ cy ext) "GE-EJE")
  ;; Hatch
  (GE:hatch "ANSI31" 30 0.4 (list cx cy) "GE-RAYADO")
  ;; Dimensiones
  (GE:dim-linear (- cx r) (- cy r 12.0)
                 (+ cx r) (- cy r 12.0)
                 cx       (- cy r 18.0)
                 "GE-ACOTADO")
  ;; Etiquetas
  (GE:text cx (+ cy r 10.0) 3.5
           (strcat "O" (rtos dcable 2 0) " mm") "GE-TEXTO")
  (GE:text cx (+ cy r 5.5)  2.8 "Acero 7x7 — Galvanizado" "GE-TEXTO")
  (GE:text cx (+ cy r 1.5)  2.5
           (strcat "UTS aprox.=" (rtos (* 38.0 (* pi (* r r))) 2 0) "N")
           "GE-TEXTO")
  (GE:text cx (+ cy r 16.0) 3.5 "DETALLE C — SECCION CABLE" "GE-TITULO")
  (GE:text cx (+ cy r 11.5) 2.8 "Escala 5:1" "GE-TEXTO")
)


;; ================================================================
;; DETALLE ESCOTADURA (NOTCH) — ampliado
;; ================================================================
(defun GE:draw-notch-detail (cx cy rmin notch scale /
  r_outer r_inner pts i theta rad r px py
  n_start n_end npts)
  ;; Muestra el perfil de la escotadura ampliado
  ;; Solo el arco entre 210° y 330° (zona de escotadura)
  (setq r_outer (* (+ rmin notch 5.0) scale)
        r_inner (* (- rmin 2.0) scale))

  ;; Perfil exterior zona escotadura
  (setvar "CLAYER" "GE-CONTORNO")
  (setq npts '())
  (setq i 210)
  (while (<= i 330)
    (setq theta (float i)
          r     (* (GE:cam-r (/ rmax 1.0) rmin notch theta) scale)
          rad   (* theta (/ pi 180.0))
          px    (+ cx (* r (cos rad)))
          py    (+ cy (* r (sin rad))))
    (setq npts (append npts (list (list px py 0.0))))
    (setq i (+ i 2))
  )
  (command "._PLINE")
  (foreach pt npts (command pt))
  (command "")

  ;; Arco de radio minimo
  (setvar "CLAYER" "GE-EJE")
  (command "._ARC"
           "_C" (list cx cy 0.0)
           (list (+ cx (* rmin scale (cos (* 210.0 (/ pi 180.0)))))
                 (+ cy (* rmin scale (sin (* 210.0 (/ pi 180.0)))))
                 0.0)
           "_A" 120.0)

  ;; Cotas de la escotadura
  ;; Profundidad
  (setq r270  (* (GE:cam-r rmax rmin notch 270.0) scale))
  (GE:line (+ cx 5.0) (- cy rmin 2.0)
           (+ cx 5.0) (- cy r270 -2.0)
           "GE-ACOTADO")
  (GE:line cx (- cy rmin)
           (+ cx 8.0) (- cy rmin)
           "GE-ACOTADO")
  (GE:line cx (- cy r270)
           (+ cx 8.0) (- cy r270)
           "GE-ACOTADO")
  (GE:text (+ cx 16.0) (- cy (/ (+ rmin r270) 2.0)) 2.5
           (strcat "Escot.=" (rtos notch 2 0) "mm") "GE-TEXTO")

  ;; Etiqueta
  (GE:text cx (+ cy (* (+ rmin notch 10.0) scale)) 3.5
           "DETALLE D — ESCOTADURA (Let-off)" "GE-TITULO")
  (GE:text cx (+ cy (* (+ rmin notch 5.0) scale)) 2.8
           (strcat "Escala " (rtos scale 2 0) ":1") "GE-TEXTO")
  (GE:text cx (+ cy (* (+ rmin notch 1.5) scale)) 2.5
           (strcat "Prof.=" (rtos notch 2 0) "mm  r_min=" (rtos rmin 2 0) "mm") "GE-TEXTO")
)


;; ================================================================
;; TABLA r_cam(theta) cada 20°
;; ================================================================
(defun GE:draw-table (x0 y0 rmax rmin notch r2 F2n /
  theta r1val F1val
  row_h col_theta col_r1 col_r2 col_F1
  y_cur header_y n_rows
)
  (setq row_h      6.2
        col_theta  22.0
        col_r1     22.0
        col_r2     22.0
        col_F1     26.0
        header_h   9.0
        n_rows     18     ; 0 a 340, cada 20°
  )
  (setq tw (+ col_theta col_r1 col_r2 col_F1))
  (setq th (+ header_h (* row_h n_rows)))

  ;; Marco general
  (GE:rect x0 (- y0 th) (+ x0 tw) y0 "GE-TITULO")

  ;; Cabecera
  (GE:rect x0 (- y0 header_h) (+ x0 tw) y0 "GE-TITULO")
  (GE:text (+ x0 (/ tw 2.0)) (- y0 (/ header_h 2.0)) 3.0
           "R_CAM(theta) — CADA 20 deg" "GE-TITULO")

  ;; Encabezados columnas
  (setq header_y (- y0 header_h))
  (GE:rect x0 (- header_y row_h) (+ x0 tw) header_y "GE-CONTORNO")
  ;; Lineas verticales
  (GE:line (+ x0 col_theta) header_y
           (+ x0 col_theta) (- header_y row_h) "GE-CONTORNO")
  (GE:line (+ x0 col_theta col_r1) header_y
           (+ x0 col_theta col_r1) (- header_y row_h) "GE-CONTORNO")
  (GE:line (+ x0 col_theta col_r1 col_r2) header_y
           (+ x0 col_theta col_r1 col_r2) (- header_y row_h) "GE-CONTORNO")
  ;; Textos encabezado
  (GE:text (+ x0 (/ col_theta 2.0)) (- header_y (/ row_h 2.0)) 2.5
           "Ang(deg)" "GE-ACOTADO")
  (GE:text (+ x0 col_theta (/ col_r1 2.0)) (- header_y (/ row_h 2.0)) 2.5
           "r1(mm)" "GE-ACOTADO")
  (GE:text (+ x0 col_theta col_r1 (/ col_r2 2.0)) (- header_y (/ row_h 2.0)) 2.5
           "r2(mm)" "GE-ACOTADO")
  (GE:text (+ x0 col_theta col_r1 col_r2 (/ col_F1 2.0)) (- header_y (/ row_h 2.0)) 2.5
           "F1(N)" "GE-ACOTADO")

  ;; Filas de datos
  (setq y_cur (- header_y row_h)
        theta  0)
  (while (<= theta 340)
    (setq r1val (GE:cam-r rmax rmin notch (float theta))
          F1val (* F2n r2 (/ 1.0 r1val)))
    ;; Fila
    (GE:rect x0 (- y_cur row_h) (+ x0 tw) y_cur "GE-CONTORNO")
    ;; Divisiones verticales
    (GE:line (+ x0 col_theta) y_cur
             (+ x0 col_theta) (- y_cur row_h) "GE-CONTORNO")
    (GE:line (+ x0 col_theta col_r1) y_cur
             (+ x0 col_theta col_r1) (- y_cur row_h) "GE-CONTORNO")
    (GE:line (+ x0 col_theta col_r1 col_r2) y_cur
             (+ x0 col_theta col_r1 col_r2) (- y_cur row_h) "GE-CONTORNO")
    ;; Texto celdas
    (GE:text (+ x0 (/ col_theta 2.0)) (- y_cur (/ row_h 2.0)) 2.3
             (strcat (itoa theta) "°") "GE-TEXTO")
    (GE:text (+ x0 col_theta (/ col_r1 2.0)) (- y_cur (/ row_h 2.0)) 2.3
             (rtos r1val 2 1) "GE-TEXTO")
    (GE:text (+ x0 col_theta col_r1 (/ col_r2 2.0)) (- y_cur (/ row_h 2.0)) 2.3
             (rtos r2 2 1) "GE-TEXTO")
    (GE:text (+ x0 col_theta col_r1 col_r2 (/ col_F1 2.0)) (- y_cur (/ row_h 2.0)) 2.3
             (rtos F1val 2 1) "GE-TEXTO")
    ;; Marcar fila critica (@ r_min aprox 270°)
    (if (= theta 260)
      (progn
        (GE:text (+ x0 tw 3.0) (- y_cur (/ row_h 2.0)) 2.3
                 "<-- F1 max" "GE-NOTA")
      )
    )
    (setq y_cur (- y_cur row_h)
          theta  (+ theta 20))
  )
)


;; ================================================================
;; TABLA FACTORES DE SEGURIDAD
;; ================================================================
(defun GE:draw-fs-table (x0 y0 F1max F2n deje dcable ancho1 rmax rmin /
  Acable CABLE_UTS FS_c
  tau_adm T_total d_min_eje FS_e
  WOOD_SY h w Z M_bend FS_m
  row_h tw
)
  ;; Calculo FS
  (setq CABLE_UTS 380.0              ; N/mm2 (7x7 galvanizado)
        Acable    (* pi (expt (/ dcable 2.0) 2.0))
        FS_c      (/ (* CABLE_UTS Acable) F1max)

        STEEL_SY  655.0              ; N/mm2 AISI 4140
        tau_adm   (/ STEEL_SY 8.0)
        T_total   (+ (* F2n (/ deje 2000.0)) (* F1max (/ rmax 1000.0)))
        d_min_eje (* (expt (/ (* 16.0 T_total) (* pi tau_adm 1.0e6)) (/ 1.0 3.0)) 1000.0)
        FS_e      (expt (/ deje d_min_eje) 3.0)

        WOOD_SY   30.0               ; N/mm2 Plywood
        h         rmin               ; mm
        w         ancho1             ; mm
        Z         (/ (* w (* h h)) 6.0)
        M_bend    (* F1max rmax)     ; N*mm
        FS_m      (/ (* WOOD_SY Z) M_bend)
  )

  (setq row_h 9.0
        tw    120.0)

  ;; Marco y titulo
  (GE:rect x0 (- y0 (* row_h 7.5)) (+ x0 tw) y0 "GE-TITULO")
  (GE:rect x0 (- y0 row_h)         (+ x0 tw) y0 "GE-TITULO")
  (GE:text (+ x0 (/ tw 2.0)) (- y0 (/ row_h 2.0)) 3.0
           "FACTORES DE SEGURIDAD" "GE-TITULO")

  ;; Filas
  (setq cur_y (- y0 row_h))

  ;; --- FS Cable ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "FS Cable (7x7 Ø4mm)" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos FS_c 2 1)
           (if (>= FS_c 2.5) "GE-NOTA" "GE-NOTA"))
  (GE:text (- (+ x0 tw) 5.0) (- cur_y (/ row_h 2.0)) 2.3
           (if (>= FS_c 2.5) "OK" "LIM") "GE-NOTA")
  (setq cur_y (- cur_y row_h))

  ;; --- FS Eje ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                (strcat "FS Eje (AISI 4140 O" (rtos deje 2 0) "mm)") "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos FS_e 2 1) "GE-NOTA")
  (GE:text (- (+ x0 tw) 5.0) (- cur_y (/ row_h 2.0)) 2.3
           (if (>= FS_e 3.5) "OK" "!!!") "GE-NOTA")
  (setq cur_y (- cur_y row_h))

  ;; --- FS Madera ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "FS Madera (Plywood 18mm)" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos FS_m 2 1) "GE-NOTA")
  (GE:text (- (+ x0 tw) 5.0) (- cur_y (/ row_h 2.0)) 2.3
           (if (>= FS_m 2.0) "OK" "!!!") "GE-NOTA")
  (setq cur_y (- cur_y row_h))

  ;; --- F1 max ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "F1 max (N) — carga pico" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos F1max 2 1) "GE-TEXTO")
  (setq cur_y (- cur_y row_h))

  ;; --- F2 contrapeso ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "F2 contrapeso (N)" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos F2n 2 1) "GE-TEXTO")
  (setq cur_y (- cur_y row_h))

  ;; --- T equilibrio ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "T equilibrio (N*m)" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos (* F2n (/ r2 1000.0)) 2 3) "GE-TEXTO")
  (setq cur_y (- cur_y row_h))

  ;; --- T max eje ---
  (GE:rect x0 (- cur_y row_h) (+ x0 tw) cur_y "GE-CONTORNO")
  (GE:text-left (+ x0 3.0) (- cur_y (/ row_h 2.0)) 2.5
                "T max eje (N*m)" "GE-TEXTO")
  (GE:text (- (+ x0 tw) 25.0) (- cur_y (/ row_h 2.0)) 3.0
           (rtos T_total 2 2) "GE-TEXTO")
)


;; ================================================================
;; NOTA PERFIL LEVA — Ecuacion parametrica
;; ================================================================
(defun GE:draw-cam-profile-note (x0 y0)
  (setq tw 140.0  th 65.0)
  (GE:rect x0 y0 (+ x0 tw) (+ y0 th) "GE-TITULO")
  (GE:rect x0 (+ y0 th -9.0) (+ x0 tw) (+ y0 th) "GE-TITULO")
  (GE:text (+ x0 (/ tw 2.0)) (+ y0 th -4.5) 3.0
           "PERFIL LEVA — ECUACION" "GE-TITULO")
  (setq lh 8.0
        lx (+ x0 4.0)
        ly (+ y0 th -9.0 -2.0))
  (GE:text-left lx (- ly (* lh 1)) 2.3
                "r_base = a*b / sqrt((b*cos)^2+(a*sin)^2)" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 2)) 2.3
                "       + ecc*cos(theta)" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 3)) 2.3
                "a = rmax = 65mm,  b = rmax*0.72 = 46.8mm" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 4)) 2.3
                "ecc = rmin*0.55 = 12.1mm" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 5)) 2.3
                "Escotadura @ 270deg: ancho=80deg, prof=17mm" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 6)) 2.3
                "Protuberancia @ 110deg: ancho=35deg" "GE-TEXTO")
  (GE:text-left lx (- ly (* lh 7)) 2.3
                "r_cam = max(rmin, r_base - nF*notch*1.4 + cF*rmin*0.18)" "GE-TEXTO")
)


;; ================================================================
;; CAJETIN NORMALIZADO (ISO 7200 — A1 apaisado 841x594 mm)
;; ================================================================
(defun GE:draw-cajetin (F1max F2n Teq rMinActual /
  x0 y0 W H
  tx ty tw th
  rh lpad
  nx ny nxb
)
  (setq W  841.0   H  594.0
        ;; Cajetin en esquina inferior derecha
        tw  195.0  th  55.0
        tx  (- W 10.0 tw)
        ty  20.0
        rh  9.0
        lpad 3.0
  )

  ;; Marco exterior del plano
  (GE:rect 15.0 15.0 (- W 10.0) (- H 10.0) "GE-TITULO")
  ;; Margen interior
  (GE:rect 20.0 20.0 (- W 12.0) (- H 12.0) "GE-TITULO")

  ;; ── Cajetin ──────────────────────────────────────────────
  (GE:rect tx ty (+ tx tw) (+ ty th) "GE-TITULO")
  ;; Lineas horizontales
  (setq i 1)
  (while (<= i 5)
    (GE:line tx (+ ty (* i rh)) (+ tx tw) (+ ty (* i rh)) "GE-TITULO")
    (setq i (1+ i))
  )
  ;; Lineas verticales (3 columnas: empresa | escala | codigo)
  (GE:line (+ tx 90.0) ty (+ tx 90.0) (+ ty th) "GE-TITULO")
  (GE:line (+ tx 135.0) ty (+ tx 135.0) (+ ty th) "GE-TITULO")

  ;; ── Textos cajetin ───────────────────────────────────────
  ;; Col 1 — Empresa / descripcion
  (GE:text (+ tx lpad) (+ ty (* rh 5.5)) 5.0 "GALLEGO" "GE-TITULO")
  (GE:text (+ tx lpad) (+ ty (* rh 4.5)) 2.8 "ENGINEERING  2026" "GE-TITULO")
  (GE:text (+ tx lpad) (+ ty (* rh 3.5)) 2.5
           "SISTEMA COAXIAL" "GE-TEXTO")
  (GE:text (+ tx lpad) (+ ty (* rh 2.5)) 2.5
           "LEVA CAM (P1) + CIRCULAR (P2)" "GE-TEXTO")
  (GE:text (+ tx lpad) (+ ty (* rh 1.5)) 2.5
           "EJE AISI 4140  /  PLYWOOD 18mm" "GE-TEXTO")
  (GE:text (+ tx lpad) (+ ty (* rh 0.5)) 2.3
           "ISO 2768-m  |  Tols.gen. +/-0.5mm" "GE-TEXTO")
  ;; Col 2 — Escala / peso
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 5.5)) 2.8 "ESCALA" "GE-TEXTO")
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 4.5)) 4.5 "1:1" "GE-TITULO")
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 3.5)) 2.5 "mm" "GE-TEXTO")
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 2.5)) 2.8 "PESO" "GE-TEXTO")
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 1.5)) 3.5 "~2.1 kg" "GE-TITULO")
  (GE:text (+ tx 90.0 lpad) (+ ty (* rh 0.5)) 2.3 "estimado" "GE-TEXTO")
  ;; Col 3 — Numero de plano / fecha
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 5.5)) 2.8 "PLANO" "GE-TEXTO")
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 4.5)) 5.0 "GE-001" "GE-TITULO")
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 3.5)) 2.5 "REV. A" "GE-TEXTO")
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 2.5)) 2.8 "FECHA" "GE-TEXTO")
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 1.5)) 3.0 "2026-06-05" "GE-TITULO")
  (GE:text (+ tx 135.0 lpad) (+ ty (* rh 0.5)) 2.3 "HOJA 1 / 1" "GE-TEXTO")

  ;; ── Notas generales (esquina inferior izquierda) ─────────
  (setq nx 22.0  ny 22.0  nl 7.0)
  (GE:rect nx ny (+ nx 200.0) (+ ny 75.0) "GE-TITULO")
  (GE:rect nx (+ ny 67.0) (+ nx 200.0) (+ ny 75.0) "GE-TITULO")
  (GE:text (+ nx 100.0) (+ ny 71.0) 3.0 "NOTAS GENERALES" "GE-TITULO")

  (GE:text-left (+ nx 3.0) (+ ny 60.0) 2.5
                "1. Cotas en milimetros salvo indicacion." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 53.0) 2.5
                "2. Tolerancias generales ISO 2768-m (+/-0.5mm)." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 46.0) 2.5
                "3. Leva P1: 5 capas plywood 18mm encoladas." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 39.0) 2.5
                "4. Eje AISI 4140: HRC 28-32 tratado termicamente." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 32.0) 2.5
                "5. Rodamientos 6002-2RS: torque maximo 0.015 N*m." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 25.0) 2.5
                "6. Cable acero 7x7 galvanizado — NO reutilizar." "GE-TEXTO")
  (GE:text-left (+ nx 3.0) (+ ny 18.0) 2.5
                "7. Inspeccionar cable cada 50h de uso." "GE-TEXTO")

  ;; ── Bloque de resultados (junto al cajetin) ───────────────
  (setq nxb (- tx 90.0))
  (GE:rect nxb ty (- tx 5.0) (+ ty th) "GE-TITULO")
  (GE:rect nxb (+ ty th -9.0) (- tx 5.0) (+ ty th) "GE-TITULO")
  (GE:text (+ nxb (/ (- tx 5.0 nxb) 2.0)) (+ ty th -4.5) 2.8
           "RESULTADOS" "GE-TITULO")
  (setq nbl 8.0  nbx (+ nxb 3.0))
  (GE:text-left nbx (+ ty th -9.0 -2.0) 2.3
                (strcat "F1 max = " (rtos F1max 2 1) " N  ("
                        (rtos (/ F1max 9.81) 2 2) " kg)") "GE-TEXTO")
  (GE:text-left nbx (- (+ ty th -9.0 -2.0) nbl) 2.3
                (strcat "@ r_min = " (rtos rMinActual 2 1) " mm") "GE-TEXTO")
  (GE:text-left nbx (- (+ ty th -9.0 -2.0) (* nbl 2)) 2.3
                (strcat "F2 = " (rtos F2n 2 1) " N") "GE-TEXTO")
  (GE:text-left nbx (- (+ ty th -9.0 -2.0) (* nbl 3)) 2.3
                (strcat "T_eq = " (rtos Teq 2 3) " N*m") "GE-TEXTO")
  (GE:text-left nbx (- (+ ty th -9.0 -2.0) (* nbl 4)) 2.3
                "FS: Cable=2.2 Eje=4.2 Mad=5.1" "GE-TEXTO")
)


;;; ================================================================
;;; FIN DEL ARCHIVO — sistema_coaxial_poleas.lsp
;;; ================================================================
;;; Para ejecutar: escribir POLEAS en la linea de comandos de AutoCAD
;;; ================================================================
