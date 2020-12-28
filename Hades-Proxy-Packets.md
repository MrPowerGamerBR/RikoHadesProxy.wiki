# Protocolo diretamente do `app.js`

Como o código do `app.js` não é ofuscado e nem minificado, é possível ver todos os pacotes que o Home Broker espera do servidor e quais pacotes do Home Broker envia para o servidor!

## Enviado pelo Browser
```js
    this.objSender = {
      cOrder: ['03', _OrderModule_SenderModule_CancelOrderMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_12__.default.exec],
      dOrder: ['01', _v2_submodules_MessageModule_Order_senders_NewOrderMsgSender_js__WEBPACK_IMPORTED_MODULE_34__.default.exec],
      dOrderStrategy: ['31', _v2_submodules_MessageModule_Order_senders_OrderStrategyMsgSender_js__WEBPACK_IMPORTED_MODULE_40__.default.exec],
      eChangeStrategy: ['32', _v2_submodules_MessageModule_Order_senders_ChangeStrategyMsgSender_js__WEBPACK_IMPORTED_MODULE_15__.default.exec],
      eOrder: ['04', _OrderModule_SenderModule_EditOrderMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_19__.default.exec],
      rActiveStrategies: ['34', _v2_submodules_MessageModule_Order_senders_ActiveStrategiesMsgSender_js__WEBPACK_IMPORTED_MODULE_2__.default.exec],
      rBrokInvoiceDate: ['06', _v2_src_MessageModule_Order_senders_RequestBrokerageInvoiceDateMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_48__.default.exec],
      rChangeRoutingPassword: ['24', _v2_src_MessageModule_Order_senders_ChangeSignatureMsgSender_js__WEBPACK_IMPORTED_MODULE_14__.default.exec],
      rCloseOrder: ['15', _v2_submodules_MessageModule_Order_senders_ClientLogoutOrderMsgSender_js__WEBPACK_IMPORTED_MODULE_16__.default.exec],
      rFinancialBalance: ['05', _v2_src_MessageModule_Order_senders_RequestFinancialBalanceMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_50__.default.exec],
      rFinancialStatement: ['08', _v2_src_MessageModule_Order_senders_RequestFinancialStatementMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_51__.default.exec],
      rBrokInvoice: ['12', _v2_src_MessageModule_Order_senders_RequestBrokerageInvoiceMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_49__.default.exec],
      rPerformanceReport: ['', () => {}],
      rProceedsExpected: ['09', _v2_src_MessageModule_Order_senders_RequestProceedsExpectedMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_52__.default.exec],
      rResetPassword: ['25', _v2_src_MessageModule_Order_senders_ResetSignatureMsgSender_js__WEBPACK_IMPORTED_MODULE_53__.default.exec],
      rValidatePassword: ['26', _OrderModule_SenderModule_ValidatePasswordMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_57__.default.exec],
      sAddStrategy: ['33', _v2_submodules_MessageModule_Order_senders_AddStrategyMsgSender_js__WEBPACK_IMPORTED_MODULE_4__.default.exec],
      sImAliveOrder: ['11', _OrderModule_SenderModule_ImAliveOrderMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_27__.default.exec],
      sListOrder: ['16', _v2_submodules_MessageModule_Order_senders_OrderListMsgSender_js__WEBPACK_IMPORTED_MODULE_37__.default.exec],
      sLoginExecution: ['10', _OrderModule_SenderModule_LoginOrderHbAppMsgSenderServiceControl_js__WEBPACK_IMPORTED_MODULE_31__.default.exec],
      sNewSubscribePosition: ['20', _OrderModule_SenderModule_NewSubscribePositionSenderSvcControl_js__WEBPACK_IMPORTED_MODULE_35__.default.exec],
      sRLPResponse: ['11', _v2_submodules_MessageModule_Order_senders_RLPResponseMsgSender_js__WEBPACK_IMPORTED_MODULE_45__.default.exec],
      sSuitabilityResponse: ['35', _v2_submodules_MessageModule_Order_senders_SuitabilityMsgSender_js__WEBPACK_IMPORTED_MODULE_56__.default.exec]
    };
```

## Enviado pelo Server
```js
    const accountInfoMsgServiceControl = new _v2_submodules_MessageModule_InfoProxy_receivers_AccountInfoMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_0__.default(this);
    this.objReceiver = {
      '00': () => {},
      '01': _v2_submodules_MessageModule_Order_receivers_OrderMsgReceiver_js__WEBPACK_IMPORTED_MODULE_38__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_OrderMsgReceiver_js__WEBPACK_IMPORTED_MODULE_38__.default),
      '03': _OrderModule_ReceiverModule_CustodiaMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_18__.default.exec.bind(_OrderModule_ReceiverModule_CustodiaMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_18__.default),
      '05': _OrderModule_ReceiverModule_MsgResultMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_33__.default.exec.bind(_OrderModule_ReceiverModule_MsgResultMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_33__.default),
      '07': _v2_submodules_MessageModule_Order_receivers_ConnectionStateMsgReceiver_js__WEBPACK_IMPORTED_MODULE_17__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_ConnectionStateMsgReceiver_js__WEBPACK_IMPORTED_MODULE_17__.default),
      '08': _v2_submodules_MessageModule_Order_receivers_FinancialBalanceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_22__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_FinancialBalanceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_22__.default),
      '09': _v2_src_MessageModule_Order_receivers_BrokerageInvoiceDatesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_6__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceDatesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_6__.default),
      10: _v2_src_MessageModule_Order_receivers_BrokerageInvoiceNotesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_9__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceNotesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_9__.default),
      12: _v2_src_MessageModule_Order_receivers_BrokerageInvoiceTableLineMsgReceiver_js__WEBPACK_IMPORTED_MODULE_10__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceTableLineMsgReceiver_js__WEBPACK_IMPORTED_MODULE_10__.default),
      13: _v2_src_MessageModule_Order_receivers_FinancialStatementHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_23__.default.exec.bind(_v2_src_MessageModule_Order_receivers_FinancialStatementHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_23__.default),
      14: _v2_src_MessageModule_Order_receivers_FinancialStatementItemsMsgReceiver_js__WEBPACK_IMPORTED_MODULE_24__.default.exec.bind(_v2_src_MessageModule_Order_receivers_FinancialStatementItemsMsgReceiver_js__WEBPACK_IMPORTED_MODULE_24__.default),
      15: _v2_src_MessageModule_Order_receivers_ProceedsExpectedHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_43__.default.exec.bind(_v2_src_MessageModule_Order_receivers_ProceedsExpectedHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_43__.default),
      16: _v2_src_MessageModule_Order_receivers_ProceedsExpectedItemsMsgReceiver_js__WEBPACK_IMPORTED_MODULE_44__.default.exec.bind(_v2_src_MessageModule_Order_receivers_ProceedsExpectedItemsMsgReceiver_js__WEBPACK_IMPORTED_MODULE_44__.default),
      19: accountInfoMsgServiceControl.exec.bind(accountInfoMsgServiceControl),
      20: _v2_submodules_MessageModule_Order_receivers_BrokerInfoMsgReceiver_js__WEBPACK_IMPORTED_MODULE_60__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_BrokerInfoMsgReceiver_js__WEBPACK_IMPORTED_MODULE_60__.default),
      21: _v2_submodules_MessageModule_Order_receivers_HistoryResultMsgReceiver_js__WEBPACK_IMPORTED_MODULE_26__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_HistoryResultMsgReceiver_js__WEBPACK_IMPORTED_MODULE_26__.default),
      22: msgArgs => {
        return _v2_submodules_MessageModule_InfoProxy_receivers_PassValidationMsgReceiver_js__WEBPACK_IMPORTED_MODULE_41__.default.exec(msgArgs, strResult => {
          const nWaitingValidation = '6'; // esse estado foi criado para quando hÃ¡ delay no retorno do OMS

          if (strResult !== nWaitingValidation) {
            const strMessage = {
              1: `${_v2_submodules_I18nModule_i18n_js__WEBPACK_IMPORTED_MODULE_58__.default.instant('chart.hints.passIncorrect')}`,
              2: `${_v2_submodules_I18nModule_i18n_js__WEBPACK_IMPORTED_MODULE_58__.default.instant('chart.hints.passIncorrect')}`,
              3: `${_v2_submodules_I18nModule_i18n_js__WEBPACK_IMPORTED_MODULE_58__.default.instant('chart.hints.passdBlocked')}`,
              4: `${_v2_submodules_I18nModule_i18n_js__WEBPACK_IMPORTED_MODULE_58__.default.instant('chart.hints.passExpired')}`
            }[strResult] || 'Mensagem Desconhecida';
            _v2_submodules_SharedModule_EletronicPasswordControl_js__WEBPACK_IMPORTED_MODULE_20__.default.clearAllPasswordFields();
            _ModalModule_AlertManager_js__WEBPACK_IMPORTED_MODULE_5__.default.create('MessagerOrderServiceControl.PassValidationMsgReceiver.22', {
              strMessage,
              bOkBtn: true,
              strIcon: '$errorIcon'
            });
          }
        });
      },
      23: () => {},
      24: _OrderModule_ReceiverModule_IntradayMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_28__.default.exec.bind(_OrderModule_ReceiverModule_IntradayMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_28__.default),
      25: _OrderModule_ReceiverModule_PosResultMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_42__.default.exec.bind(_OrderModule_ReceiverModule_PosResultMsgServiceControl_js__WEBPACK_IMPORTED_MODULE_42__.default),
      26: _v2_src_MessageModule_Order_receivers_ChangeSignatureMsgReceiver_js__WEBPACK_IMPORTED_MODULE_13__.default.exec.bind(_v2_src_MessageModule_Order_receivers_ChangeSignatureMsgReceiver_js__WEBPACK_IMPORTED_MODULE_13__.default),
      27: _OrderModule_ReceiverModule_LoginResultExecutionMsgReceiverServiceControl_js__WEBPACK_IMPORTED_MODULE_32__.default.exec.bind(_OrderModule_ReceiverModule_LoginResultExecutionMsgReceiverServiceControl_js__WEBPACK_IMPORTED_MODULE_32__.default),
      28: _v2_submodules_MessageModule_Order_receivers_RLPTermMsgReceiver_js__WEBPACK_IMPORTED_MODULE_46__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_RLPTermMsgReceiver_js__WEBPACK_IMPORTED_MODULE_46__.default),
      29: _v2_src_MessageModule_Order_receivers_FinancialBalanceFullMsgReceiver_js__WEBPACK_IMPORTED_MODULE_21__.default.exec.bind(_v2_src_MessageModule_Order_receivers_FinancialBalanceFullMsgReceiver_js__WEBPACK_IMPORTED_MODULE_21__.default),
      32: _v2_submodules_MessageModule_Order_receivers_StrategyResponseMsgReceiver_js__WEBPACK_IMPORTED_MODULE_54__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_StrategyResponseMsgReceiver_js__WEBPACK_IMPORTED_MODULE_54__.default),
      33: _v2_submodules_MessageModule_Order_receivers_ActiveStrategiesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_1__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_ActiveStrategiesMsgReceiver_js__WEBPACK_IMPORTED_MODULE_1__.default),
      34: _v2_submodules_MessageModule_Order_receivers_OCOServiceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_36__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_OCOServiceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_36__.default),
      35: _v2_submodules_MessageModule_Order_receivers_OrderStrategyMsgReceiver_js__WEBPACK_IMPORTED_MODULE_39__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_OrderStrategyMsgReceiver_js__WEBPACK_IMPORTED_MODULE_39__.default),
      36: _v2_submodules_MessageModule_Order_receivers_AddStrategyMsgReceiver_js__WEBPACK_IMPORTED_MODULE_3__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_AddStrategyMsgReceiver_js__WEBPACK_IMPORTED_MODULE_3__.default),
      37: _v2_submodules_MessageModule_Order_receivers_SuitabilityMsgReceiver_js__WEBPACK_IMPORTED_MODULE_55__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_SuitabilityMsgReceiver_js__WEBPACK_IMPORTED_MODULE_55__.default),
      38: _v2_submodules_MessageModule_Order_receivers_BrokerPermissionMsgReceiver_js__WEBPACK_IMPORTED_MODULE_59__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_BrokerPermissionMsgReceiver_js__WEBPACK_IMPORTED_MODULE_59__.default),
      39: _v2_src_MessageModule_Order_receivers_BrokerageInvoiceHeadFootMsgReceiverBMF_js__WEBPACK_IMPORTED_MODULE_8__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceHeadFootMsgReceiverBMF_js__WEBPACK_IMPORTED_MODULE_8__.default),
      40: _v2_src_MessageModule_Order_receivers_BrokerageInvoiceTableLineMsgReceiverBMF_js__WEBPACK_IMPORTED_MODULE_11__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceTableLineMsgReceiverBMF_js__WEBPACK_IMPORTED_MODULE_11__.default),
      41: _v2_src_MessageModule_Order_receivers_BrokerageInvoiceHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_7__.default.exec.bind(_v2_src_MessageModule_Order_receivers_BrokerageInvoiceHeadFootMsgReceiver_js__WEBPACK_IMPORTED_MODULE_7__.default),
      42: _v2_submodules_MessageModule_Order_receivers_RealTimeFinancialBalanceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_47__.default.exec.bind(_v2_submodules_MessageModule_Order_receivers_RealTimeFinancialBalanceMsgReceiver_js__WEBPACK_IMPORTED_MODULE_47__.default)
    };
  }
```

# Como os pacotes são formados?
**Exemplo de um pacote:** `25|2701|1234567||1|MGLU3|B|0|0|0.0000|0.0000|2|1|24|0|24.9700|0.0000|0`

Você pode apenas separar por `|` o payload, sendo o primeiro elemento da lista o Packet ID. (Neste caso, `25`)

Packet IDs possuem padding, ou seja, `01` em vez de `1`