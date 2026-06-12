**Data base Table**
@EndUserText.label : 'Table for  IPR Scraps at Reconciliation(ZDDE-00102197)'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zops_ipr_cal {
  @AbapCatalog.foreignKey.screenCheck : true
  key mandt            : mandt not null
    with foreign key t000
      where mandt = zops_ipr_cal.mandt;
  @AbapCatalog.foreignKey.screenCheck : true
  key process_order    : aufnr not null
    with foreign key aufk
      where mandt = zops_ipr_cal.mandt
        and aufnr = zops_ipr_cal.process_order;
  @AbapCatalog.foreignKey.screenCheck : true
  key plant            : werks_d not null
    with foreign key t001w
      where mandt = zops_ipr_cal.mandt
        and werks = zops_ipr_cal.plant;
  @AbapCatalog.foreignKey.screenCheck : true
  key component        : matnr not null
    with foreign key mara
      where mandt = zops_ipr_cal.mandt
        and matnr = zops_ipr_cal.component;
  @AbapCatalog.foreignKey.screenCheck : true
  key compbatch        : charg_d not null
    with foreign key mch1
      where mandt = zops_ipr_cal.mandt
        and matnr = zops_ipr_cal.component
        and charg = zops_ipr_cal.compbatch;
  comp_description     : maktx;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  requirement_qty      : bdmng;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.gmein'
  order_qty            : gamng;
  material             : matnr;
  material_description : auftext;
  order_batch          : charg_d;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.amein'
  good_receipt         : co_wemng;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  goods_issue_qty      : enmng;
  gmein                : meins;
  meins                : meins;
  erfme                : erfme;
  uom                  : meins;
  uoe                  : erfme;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  planned_gi_qty       : enmng;
  amein                : co_aufme;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  scrapqty             : enmng;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  lossqty              : enmng;
  @Semantics.quantity.unitOfMeasure : 'zops_ipr_cal.meins'
  reversalqty          : enmng;
  "%admin"             : include zops_st_changedet;

}


**Data Definition (Interface View) - ZOPS_I_CAL_IPR_SCRAPS**
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'IPR Scrap and Loss Posting'
@Metadata.ignorePropagatedAnnotations: true
@VDM.viewType: #BASIC
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define root view entity ZOPS_I_CAL_IPR_SCRAPS
  as select distinct from zops_i_afko_wrapper as afko
    inner join            zops_i_aufk         as aufk        on aufk.OrderID = afko.OrderID
    inner join            zconstants_ops      as zconst_jest on  zconst_jest.repid = 'ZOPS_I_CAL_IPR_SCRAPS'
                                                             and zconst_jest.const = 'LC_STATUS'
    inner join            I_ACMSystemStatus   as jest        on  aufk.ControllingObject              = jest.ApplicationStatusObject
                                                             and zconst_jest.value                   = jest.StatusProfileName
                                                             and jest.ChangeDocumentStatusIsInactive is initial
    inner join            zops_i_afpo         as afpo        on afpo.OrderID = afko.OrderID
    inner join            zconstants_ops      as zconst1     on  zconst1.repid = 'ZOPS_I_CAL_IPR_SCRAPS'
                                                             and zconst1.const = 'LC_BWART'
    inner join            zops_i_resb         as resb        on  resb.ReferenceOrder = afko.OrderID
                                                             and zconst1.value       = resb.GoodsMovementType
                                                             and resb.BaseUnit       = afko.BaseUnit
    inner join            zconstants_ops      as zconst      on  zconst.repid = 'ZOPS_I_CAL_IPR_SCRAPS'
                                                             and zconst.const = 'LC_Y0'
    inner join            zops_i_marc         as marc        on  marc.Matnr   = resb.Material
                                                             and zconst.value = marc.Zztollingsce

    inner join            zops_i_makt         as makt        on  makt.Material = marc.Matnr
                                                             and makt.Language = $session.system_language

    left outer join       zops_ipr_cal        as iprcal      on  iprcal.process_order = afko.OrderID
                                                             and iprcal.plant         = aufk.Plant
                                                             and iprcal.component     = resb.Material
                                                             and iprcal.compbatch     = resb.Batch
{

  key             afko.OrderID                        as process_order,
  key             aufk.Plant                          as plant,
  key             resb.Material                       as component,
  key             resb.Batch                          as compbatch,
                  makt.MaterialName                   as comp_description,
                  resb.BaseUnit                       as uom,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  resb.ResvnItmRequiredQtyInBaseUnit  as requirement_qty,
                  @Semantics.quantity.unitOfMeasure: 'GMEIN'
                  afko.OrderPlannedTotalQty           as order_qty,
                  afko.Material                       as material,
                  aufk.OrderDescription               as material_description,
                  afpo.Batch                          as order_batch,
                  @Semantics.quantity.unitOfMeasure: 'AMEIN'
                  afpo.MfgOrderItemGoodsReceiptQty    as good_receipt,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  resb.ResvnItmWithdrawnQtyInBaseUnit as goods_issue_qty,
                  afko.BaseUnit                       as gmein,
                  resb.BaseUnit                       as meins,
                  afpo.ProductionUnit                 as amein,
                  iprcal.erfme                        as erfme,
                  resb.EntryUnit                      as uoe,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  iprcal.planned_gi_qty               as planned_gi_qty,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  iprcal.scrapqty                     as scrapqty,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  iprcal.lossqty                      as lossqty,
                  @Semantics.quantity.unitOfMeasure: 'MEINS'
                  iprcal.reversalqty                  as reversalqty,
                  @Semantics.user.createdBy: true
                  iprcal.createdby                    as Createdby,
                  @Semantics.systemDateTime.createdAt: true
                  iprcal.createdon                    as Createdon,
                  @Semantics.user.lastChangedBy: true
                  iprcal.lastmodifiedby               as Lastmodifiedby,
                  @Semantics.systemDateTime.lastChangedAt: true
                  iprcal.lastchangedat                as Lastchangedat,
                  @Semantics.systemDateTime.localInstanceLastChangedAt: true
                  iprcal.locallastchangedat           as Locallastchangedat
}


**Data Definition (consumption View)**  - **ZOPS_C_CAL_IPR_SCRAPS**
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'IPR Scrap and Loss Posting'
@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
@VDM.viewType: #CONSUMPTION
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #M,
    dataClass: #MIXED
}

define root view entity ZOPS_C_CAL_IPR_SCRAPS
  provider contract transactional_query
  as projection on ZOPS_I_CAL_IPR_SCRAPS
{
  key process_order,
  key plant,
  key component,
  key compbatch,
      comp_description,
      uom,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      requirement_qty,
      @Semantics.quantity.unitOfMeasure: 'GMEIN'
      order_qty,
      material,
      material_description,
      order_batch,
      @Semantics.quantity.unitOfMeasure: 'AMEIN'
      good_receipt,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      goods_issue_qty,
      gmein,
      meins,
      amein,
      uoe,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      planned_gi_qty,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      scrapqty,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      lossqty,
      @Semantics.quantity.unitOfMeasure: 'MEINS'
      reversalqty,
      Lastchangedat,
      Createdby,
      Createdon,
      Lastmodifiedby,
      Locallastchangedat
}
where compbatch <> ' '


**Behaviour   Definition for Interface View - ZOPS_I_CAL_IPR_SCRAPS**

managed implementation in class zops_cl_cal_ipr_scraps unique;
strict ( 2 );
with draft;
define behavior for ZOPS_I_CAL_IPR_SCRAPS alias processorder
persistent table zops_ipr_cal
draft table zipr_scrap_draft query ZOPS_I_CAL_IPR_SCRAPS_DT
lock master
total etag lastchangedat
authorization master ( instance )

{
  create;
  update;
  delete;
  draft action ( features : instance ) Edit;
  draft action Activate;
  draft action Discard;
  draft action Resume;
  action ( features : instance ) CalculateScrap parameter ZOPS_AE_CAL_SCRAP result [1] $self;
  validation Update_DB on save { create; update; }
  draft determine action Prepare
  { validation Update_DB;
  }

  mapping for zops_ipr_cal
  {
    process_order = process_order;
    plant = plant;
    component = component;
    compbatch = compbatch;
    uom = uom;
    comp_description = comp_description;
    requirement_qty = requirement_qty;
    order_qty = order_qty;
    material = material;
    material_description = material_description;
    order_batch = order_batch;
    good_receipt = good_receipt;
    goods_issue_qty = goods_issue_qty;
    gmein = gmein;
    meins = meins;
    amein = amein;
    erfme = erfme;
    uoe = uoe;
    planned_gi_qty = planned_gi_qty;
    scrapqty = scrapqty;
    lossqty = lossqty;
    reversalqty = reversalqty;
    lastchangedat = lastchangedat;
    Createdby = createdby;
    Createdon = createdon;
    Lastmodifiedby = lastmodifiedby;
    Locallastchangedat = locallastchangedat;
  }
}

**Behav Def for consumption View ZOPS_C_CAL_IPR_SCRAPS**
projection;
strict ( 2 );
use draft;
define behavior for ZOPS_C_CAL_IPR_SCRAPS alias processorder
{
  use update;
  use action CalculateScrap;
  use action Edit;
  use action Activate;
  use action Discard;
  use action Resume;
  use action Prepare;
}

**Metadata**
@Metadata.layer: #CUSTOMER
@UI: {
    headerInfo: { typeName:       'IPR Scrap and Loss Posting',
                     title.label   : 'IPR Scrap and Loss Posting',
                     typeNamePlural: 'IPR Scrap and Loss Posting',
                     title         : { type: #STANDARD,
                                       value: 'Process_Order'
                                      } } }
annotate entity ZOPS_C_CAL_IPR_SCRAPS with
{

  @UI: {
        facet:          [
{
id:            'Scrap_qty',
purpose:       #STANDARD,
type:          #IDENTIFICATION_REFERENCE,
label:         'ScrapQty'
}
] }

  @UI: { lineItem: [{ position: 10 },
                   { position: 10, type: #FOR_ACTION, dataAction: 'CalculateScrap', label: 'Calculate Scrap', invocationGrouping: #CHANGE_SET }],
       selectionField: [{position: 10 }]
      }

  @Consumption.filter:{mandatory: true }
  @UI.identification: [{hidden: true}]
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_ProcessOrderStdVH' , element: 'ProcessOrder' }, useForValidation: true }]
  @EndUserText.label: 'Process Order'
  process_order;
  @Consumption.filter:{mandatory: true }
  @UI.identification                : [{ position: 20,importance: #HIGH, label: 'Plant' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 20, importance: #HIGH }]
  @UI.selectionField                : [{ position: 20}]
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PlantVH' , element: 'Plant' }, useForValidation: true }]
  @EndUserText.label: 'Plant'
  plant;
  @UI.identification                : [{ position: 30,importance: #HIGH, label: 'Order Qty' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 30, importance: #HIGH }]
  @EndUserText.label: 'Order Qty'
  order_qty;
  @UI.identification                : [{ position: 40,importance: #HIGH, label: 'Unit Of Measure' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 40, importance: #HIGH }]
  @EndUserText.label: 'Unit Of Measure'
  uom;
  @UI.identification                : [{ position: 50,importance: #HIGH, label: 'Material' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 50, importance: #HIGH }]
  @EndUserText.label: 'Material'
  material;
  @UI.identification                : [{ position: 60,importance: #HIGH, label: 'Material Description' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 60, importance: #HIGH }]
  @EndUserText.label: 'Material Description'
  material_description;
  @UI.identification                : [{ position: 70,importance: #HIGH, label: 'Order Batch' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 70, importance: #HIGH }]
  @EndUserText.label: 'Order Batch'
  order_batch;
  @UI.identification                : [{ position: 80,importance: #HIGH, label: 'Component' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 80, importance: #HIGH }]
  @EndUserText.label: 'Component'
  component;
  @UI.identification                : [{ position: 90,importance: #HIGH, label: 'Comp Description' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 90, importance: #HIGH }]
  @EndUserText.label: 'Comp Description'
  comp_description;
  @UI.identification                : [{ position: 100,importance: #HIGH, label: 'Comp Batch' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 100, importance: #HIGH }]
  @EndUserText.label: 'Comp Batch'
  compbatch;
  @UI.identification                : [{ position: 110,importance: #HIGH, label: 'Requirement Qty' }]
  @UI.identification: [{hidden: true}]
  @UI.lineItem                      : [{ position: 110, importance: #HIGH }]
  @EndUserText.label: 'Requirement Qty'
  requirement_qty;
  @UI.identification                : [{ position: 120,importance: #HIGH, label: 'Good Receipt' }]
  @UI.lineItem                      : [{ position: 120, importance: #HIGH }]
  @EndUserText.label: 'Good Receipt'
  good_receipt;
  @UI.identification                : [{ position: 130,importance: #HIGH, label: 'Goods Issue Qty ' }]
  @UI.lineItem                      : [{ position: 130, importance: #HIGH }]
  @EndUserText.label: 'GI Qty'
  goods_issue_qty;
  @UI.identification                : [{ position: 140,importance: #HIGH, label: 'Planned GI Qty' }]
  @UI.lineItem                      : [{ position: 140, importance: #HIGH }]
  @EndUserText.label: 'Planned GI Qty'
  planned_gi_qty;
  @UI.identification                : [{ position: 150,importance: #HIGH, label: 'Scrap for Component ' }]
  @UI.lineItem                      : [{ position: 150, importance: #HIGH }]
  @EndUserText.label: 'Scrap for Component'
  scrapqty;
  @UI.identification                : [{ position: 160,importance: #HIGH, label: 'Loss for Component' }]
  @UI.lineItem                      : [{ position: 160, importance: #HIGH }]
  @EndUserText.label: 'Loss for Component'
  lossqty;
  @UI.identification                : [{ position: 170,importance: #HIGH, label: 'Reversal of Component' }]
  @UI.lineItem                      : [{ position: 170, importance: #HIGH }]
  @EndUserText.label: 'Reversal of Component'
  reversalqty;  
  @UI.identification                : [{ position: 180,importance: #HIGH, label: 'Unit of Entry' }]
  @UI.lineItem                      : [{ position: 180, importance: #HIGH }]
  @EndUserText.label: 'Unit Of Entry'
  uoe;
}


**Class**

CLASS lhc_processorder DEFINITION INHERITING FROM cl_abap_behavior_handler FINAL.
  PRIVATE SECTION.

    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR processorder RESULT result.

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR processorder RESULT result.

    METHODS update_db FOR VALIDATE ON SAVE
      IMPORTING keys FOR processorder~update_db.

    METHODS calculatescrap FOR MODIFY
      IMPORTING keys FOR ACTION processorder~calculatescrap RESULT result.

    METHODS enqeue_table
      IMPORTING iv_table_name  TYPE rstable-tabname
      RETURNING VALUE(rv_lock) TYPE abap_bool.

    METHODS dequeue_table
      IMPORTING iv_table_name TYPE rstable-tabname.


ENDCLASS.

CLASS lhc_processorder IMPLEMENTATION.

  METHOD get_instance_features.

    READ ENTITIES OF zops_i_cal_ipr_scraps  IN LOCAL MODE
         ENTITY processorder
         ALL FIELDS WITH CORRESPONDING #( keys )
         RESULT DATA(lt_diff).
    result = VALUE #( FOR key IN keys
    FOR ls_res IN lt_diff
                   ( %tky         = ls_res-%tky
                     %action-edit  =  if_abap_behv=>fc-o-disabled ) ).
  ENDMETHOD.

  METHOD get_instance_authorizations.
    DATA: lv_del_auth TYPE abap_bool VALUE abap_false,
          lv_upd_auth TYPE abap_bool VALUE abap_false.

    READ ENTITIES OF zops_i_cal_ipr_scraps IN LOCAL MODE
      ENTITY processorder
      ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_data)
      FAILED DATA(lt_failed).

    IF lt_data IS NOT INITIAL.

      LOOP AT lt_data ASSIGNING FIELD-SYMBOL(<lfs_data>).
        IF <lfs_data> IS ASSIGNED.
* Checking the authorization Object for data level
          IF requested_authorizations-%action-edit = if_abap_behv=>mk-on OR
            requested_authorizations-%update = if_abap_behv=>mk-on.
            AUTHORITY-CHECK OBJECT 'M_MATE_WRK'
            ID 'WERKS' FIELD <lfs_data>-plant
            ID 'ACTVT' FIELD '03'.
            IF sy-subrc = 0.
              lv_upd_auth = abap_true.
            ENDIF.
          ENDIF.
          APPEND VALUE #( LET upd_auth = COND #( WHEN lv_upd_auth = abap_true THEN if_abap_behv=>auth-allowed
                                                      ELSE if_abap_behv=>auth-unauthorized )
                             del_auth = COND #( WHEN lv_del_auth = abap_true THEN if_abap_behv=>auth-allowed
                                                      ELSE if_abap_behv=>auth-unauthorized )
                               IN
                                %tky            = <lfs_data>-%tky
                                %update         = upd_auth
                                %action-edit    = upd_auth
                             ) TO result.
        ENDIF.
      ENDLOOP.
    ENDIF.
  ENDMETHOD.

  METHOD update_db.

    CONSTANTS: lc_zops_ipr_cal TYPE rstable-tabname VALUE 'ZOPS_IPR_CAL'.

    DATA: lt_status1  TYPE STANDARD TABLE OF zops_ipr_cal.

    READ ENTITIES OF zops_i_cal_ipr_scraps IN LOCAL MODE
       ENTITY processorder
       ALL FIELDS
       WITH CORRESPONDING #( keys )
       RESULT DATA(lt_status).

    lt_status1 = CORRESPONDING #( lt_status ).
    IF lt_status1 IS NOT INITIAL.
      IF me->enqeue_table( iv_table_name =  lc_zops_ipr_cal ) = abap_true.
        MODIFY zops_ipr_cal FROM TABLE lt_status1.
        me->dequeue_table( iv_table_name = lc_zops_ipr_cal ).
      ELSE.
        APPEND VALUE #(
          %msg = new_message_with_text(
                                   severity = if_abap_behv_message=>severity-error
                                   text     = TEXT-001
                                 )
                                  ) TO reported-processorder.
      ENDIF.
    ENDIF.
  ENDMETHOD.

  METHOD calculatescrap.

    DATA : lv_scrap TYPE enmng.

    READ ENTITIES OF zops_i_cal_ipr_scraps IN LOCAL MODE
          ENTITY processorder
          ALL FIELDS
          WITH CORRESPONDING #( keys )
          RESULT DATA(lt_status).
    lv_scrap = VALUE #( keys[ 1 ]-%param-scrapforcomponent OPTIONAL ).

    ASSIGN lt_status[ 1 ] TO FIELD-SYMBOL(<lfs_status>).
    IF <lfs_status> IS ASSIGNED.
* Calculating the Loss for component and Reversal of Component based on Scrap for component value.
      <lfs_status>-scrapqty = lv_scrap.
      IF <lfs_status>-order_qty IS NOT INITIAL AND <lfs_status>-order_qty GT 0.
        <lfs_status>-planned_gi_qty =  ( ( <lfs_status>-good_receipt ) * ( <lfs_status>-requirement_qty / <lfs_status>-order_qty ) ).
      ENDIF.
      <lfs_status>-lossqty = ( <lfs_status>-goods_issue_qty - <lfs_status>-planned_gi_qty ) - <lfs_status>-scrapqty.
      <lfs_status>-reversalqty = <lfs_status>-scrapqty + <lfs_status>-lossqty.

* modify at table level
      MODIFY ENTITIES OF zops_i_cal_ipr_scraps IN LOCAL MODE
      ENTITY processorder
      UPDATE FIELDS (  planned_gi_qty scrapqty lossqty reversalqty )
      WITH VALUE #( FOR ls_input IN lt_status ( %tky = ls_input-%tky
       planned_gi_qty = <lfs_status>-planned_gi_qty
       scrapqty = <lfs_status>-scrapqty
       lossqty = <lfs_status>-lossqty
       reversalqty = <lfs_status>-reversalqty ) )
       REPORTED  DATA(lt_reported)
       FAILED DATA(lt_failed).

      result = VALUE #( FOR ls_data IN lt_status
                      ( %tky = ls_data-%tky
                        %param = ls_data ) ).
    ENDIF.

  ENDMETHOD.

  METHOD dequeue_table.
*  --- unlock the z-table --
    CALL FUNCTION 'DEQUEUE_E_TABLE'
      EXPORTING
        tabname = iv_table_name.
  ENDMETHOD.

  METHOD enqeue_table.
*  --- lock the z-table --
    CLEAR rv_lock.
    CALL FUNCTION 'ENQUEUE_E_TABLE'
      EXPORTING
        tabname        = iv_table_name
      EXCEPTIONS
        foreign_lock   = 1
        system_failure = 2
        OTHERS         = 3.
    IF  sy-subrc IS INITIAL.
      rv_lock = abap_true.

    ENDIF.
  ENDMETHOD.

ENDCLASS.
