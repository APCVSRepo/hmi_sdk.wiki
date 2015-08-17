1.	简介

SDL HMI SDK 用于简化基于SDL的界面程序开发工作。它对连接层及数据处理层的全面封装，并给出了一个UI demo。用户只需要定义界面层功能即可。

HMI 分三层结构：
1.	连接层：	用于与SDL建立消息交互连接；
2.	数据管理层：接收处理收到的Json消息，供UI层使用；
3.	UI层：		显示程序主界面；

代码基于QT 4.8.2开发，以供支持WinCE系统。

2.	三层结构

2.1.	连接层：

连接层的程序目录为connect, 入口类为SDLConnector， 调用接口函数为：
bool SDLConnector::ConnectToSDL(IMessageInterface * pMsgHandler, INetworkStatus * pNetwork)

	IMessageInterface 为消息接收接口， INetworkStatus 为网络状态监控接口。
IMessageInterface
    virtual void onRequest(Json::Value) = 0;
    virtual void onNotification(Json::Value) = 0;
    virtual void onResult(Json::Value) = 0;
    virtual void onRawData(void * p, int iLength) = 0;
    virtual void onError(std::string error) = 0;

INetworkStatus
    virtual void onConnected() = 0;
    virtual void onNetworkBroken() = 0;

2.2.	数据管理层

本层的目录为AppData. 包含AppListInterface与AppDataInterface二个类，分别用于应用程序列表管理以及应用程序数据管理。
AppListInterface
//提供给UI当前在线的App列表；
virtual std::vector <Json::Value > getNewAppJsonVector() = 0;

//通知给连接层的三个消息：进入、离开、退出；
    virtual void OnAppActivated(int appID) = 0;
    virtual void OnApplicationOut(int appID) = 0;
virtual void OnApplicationExit(int appID) = 0;

//提供给UI进入某一App获取所有数据的接口类；
virtual AppDataInterface* getAppDataInterface() = 0;

AppDataInterface
//提供给UI获取某一App的各UI界面的数据；
virtual Json::Value getShowData() = 0;
    virtual std::vector<SMenuCommand> getCommandList() = 0;
    virtual std::vector<SMenuCommand> getCommandList(int subMenuID) = 0;
    virtual Json::Value getAlertJson() = 0;
    virtual Json::Value getSlider() = 0;
    virtual Json::Value getScrollableMsgJson() = 0;
    virtual Json::Value getAudioPassThruJson() = 0;
    virtual Json::Value getInteractionJson() = 0;
    virtual std::string getUrlString() = 0;

//界面上所有响应事件需通知给连接层的消息；
    virtual void OnSoftButtonClick(int sbID, int mode) = 0;
    virtual void OnCommandClick(int appID,int cmdID) = 0;
    virtual void OnAlertResponse(int alertID, int reason) = 0;
    virtual void OnScrollMessageResponse(int smID, int reason) = 0;
    virtual void OnSliderResponse( int code, int sliderid, int sliderPosition) = 0;
    virtual void OnTTSSpeek(int speekID, int code) = 0;
    virtual void OnPerformAudioPassThru(int appID, int performaudiopassthruID, int code) = 0;
    virtual void OnPerformInteraction(int code, int performInteractionID, int choiceID) = 0;

virtual void OnMenuBtnClick(std::string btnText) = 0;

2.3.	UI层接口

UIInterface
    virtual void onAppShow(int type) = 0;
    virtual void onAppActivated(AppDataInterface* pInterface) = 0;
    virtual void onAppClose() = 0;
    virtual void onAppRefresh() = 0;

    virtual void onTestVideoStreamStart() = 0;
    virtual void onTestVideoStreamStop() = 0;

virtual void setMediaColckTimer(Json::Value jsonObj) = 0;

3.	使用方法

在main() 函数里定义

AppList m_appList;
    CUIManager m_ui;

    m_appList.setUIManager(&m_ui);
    m_appList.start();
    m_ui.setAppListInterface(&m_appList);
    m_ui.init();

3.1.	在CUIManager 中实现相应接口函数

CUIManager类继承于UIInterface接口类，在CUIManager中实现onAppShow等相关接口函数。
onAppShow(int type);
type表明需要显示哪一个界面的ID。

3.2.	在CUIManager 中声明对象

    AppDataInterface* m_pAppDataInterface;
AppListInterface* m_pAppListInterface;

3.3.	实现相关API函数

void CUIManager::init()
{
    //显示App列表主界面
}
void CUIManager::setAppListInterface(AppListInterface* pInterface)
{
    m_pAppListInterface = pInterface;
    m_pAppDataInterface = m_pAppListInterface->getAppDataInterface();
}		
其它界面的一些操作则需要用到对象m_pAppListInterface 和m_pAppDataInterface

3.4.	AppListInterface类对象使用

暂时划出App界面回到app列表主界面
m_pAppListInterface->OnApplicationOut(m_i_appID);

进入App界面
m_pAppListInterface->OnAppActivated(m_i_appID);

退出当前App界面
m_pAppListInterface->OnApplicationExit(m_i_appID);

    获取当面连接上的所有App的name和id
std::vector <Json::Value > pVecNewApp;
pVecNewApp = m_pAppListInterface->getNewAppJsonVector();
//appName
pVecNewApp.at(i)["params"]["application"]["appName"].asString().data()
//appID
pVecNewApp.at(i)["params"]["application"]["appID"].asInt()

获取到的appList中所有在线app中每一个app的Json数据例子：
{
   "jsonrpc" : "2.0",
   "method" : "BasicCommunication.OnAppRegistered",
   "params" : {
      "application" : {
         "appID" : 846930886,
         "appName" : "Sina Weibo",
         "appType" : [ "NAVIGATION" ],
         "deviceName" : "10.27.0.132",
         "hmiDisplayLanguageDesired" : "EN-US",
         "icon" : "",
         "isMediaApplication" : true,
         "ngnMediaScreenAppName" : "Sina "
      },
      "vrSynonyms" : [ "Sina Weibo" ]
   }
}

3.5.	AppDataInterface类对象使用

m_pAppDataInterface->OnSoftButtonClick(btID, mode);
// mode:     SHORT
	or LONG

m_pAppDataInterface->OnCommandClick(m_i_appID, cmdID);
m_pAppDataInterface->OnAlertResponse(alertID, reason);
//reason:     ALERT_TIMEOUT 
	or ALERT_CLICK_SOFTBUTTON 
	or ALERT_ABORTED

m_pAppDataInterface->OnScrollMessageResponse(smID, reason);
//reason:    SCROLLMESSAGE_TIMEOUT 
	or SCROLLMESSAGE_CLICK_SOFTBUTTON
	or SCROLLMESSAGE_REJECTED

m_pAppDataInterface->OnPerformAudioPassThru(m_i_appID, audioPassThruId, code);
//code:     PERFORMAUDIOPASSTHRU_TIMEOUT
	or PERFORMAUDIOPASSTHRU_RETYP
or PERFORMAUDIOPASSTHRU_DONE 
Or PERFORMAUDIOPASSTHRU_CANCEL

m_pAppDataInterface->OnPerformInteraction(code, performInteractionID, choiceID);
//code:    PERFORMINTERACTION_TIMEOUT
	Or PERFORMINTERACTION_CHOICE 

m_pAppDataInterface->OnSliderResponse(code, sliderid,sliderPosition);
//code:   SLIDER_OK
	or SLIDER_TIMEOUT
	or SLIDER_ABORTED
	
开始录音
m_pAppDataInterface->OnVRStartRecord();

结束录音
m_pAppDataInterface->OnVRCancelRecord();


获取各界面的Json数据
Json::Value getShowData();
    Json::Value getAlertJson();
    Json::Value getSlider();
    Json::Value getScrollableMsgJson();
    Json::Value getAudioPassThruJson();
Json::Value getInteractionJson();

获取其它数据
std::string getUrlString();
    std::vector<SMenuCommand> getCommandList();
    std::vector<SMenuCommand> getCommandList(int subMenuID);