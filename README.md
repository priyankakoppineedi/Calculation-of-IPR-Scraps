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
