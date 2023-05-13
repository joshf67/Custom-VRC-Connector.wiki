Welcome to the Custom-VRC-Connector wiki!
<a name='assembly'></a>
# Joshf67.ServerConnector

## Contents

- [ByteConverter](#T-Joshf67-ServerConnector-Packing-ByteConverter 'Joshf67.ServerConnector.Packing.ByteConverter')
  - [ConvertASCIIString(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertASCIIString-System-String- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertASCIIString(System.String)')
  - [ConvertASCIIStrings(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertASCIIStrings-System-String[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertASCIIStrings(System.String[])')
  - [ConvertBool(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBool-System-Boolean- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertBool(System.Boolean)')
  - [ConvertBools(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBools-System-Boolean[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertBools(System.Boolean[])')
  - [ConvertByte(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertByte-System-Byte- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertByte(System.Byte)')
  - [ConvertBytes(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBytes-System-Byte[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertBytes(System.Byte[])')
  - [ConvertChar(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertChar-System-Char- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertChar(System.Char)')
  - [ConvertChars(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertChars-System-Char[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertChars(System.Char[])')
  - [ConvertColor(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor-UnityEngine-Color- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertColor(UnityEngine.Color)')
  - [ConvertColor32(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor32-UnityEngine-Color32- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertColor32(UnityEngine.Color32)')
  - [ConvertColor32s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor32s-UnityEngine-Color32[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertColor32s(UnityEngine.Color32[])')
  - [ConvertColors(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColors-UnityEngine-Color[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertColors(UnityEngine.Color[])')
  - [ConvertDataDictionary(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataDictionary-VRC-SDK3-Data-DataDictionary- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDataDictionary(VRC.SDK3.Data.DataDictionary)')
  - [ConvertDataList(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataList-VRC-SDK3-Data-DataList- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDataList(VRC.SDK3.Data.DataList)')
  - [ConvertDataToken(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataToken-VRC-SDK3-Data-DataToken- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDataToken(VRC.SDK3.Data.DataToken)')
  - [ConvertDateTime(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDateTime-System-DateTime- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDateTime(System.DateTime)')
  - [ConvertDateTimes(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDateTimes-System-DateTime[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDateTimes(System.DateTime[])')
  - [ConvertDecimal(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDecimal-System-Decimal- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDecimal(System.Decimal)')
  - [ConvertDecimals(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDecimals-System-Decimal[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertDecimals(System.Decimal[])')
  - [ConvertGUID(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertGUID-System-Guid- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertGUID(System.Guid)')
  - [ConvertGUIDs(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertGUIDs-System-Guid[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertGUIDs(System.Guid[])')
  - [ConvertHalf(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalf-System-Single- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalf(System.Single)')
  - [ConvertHalf(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalf-System-Single[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalf(System.Single[])')
  - [ConvertHalfQuaternion(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfQuaternion-UnityEngine-Quaternion- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfQuaternion(UnityEngine.Quaternion)')
  - [ConvertHalfQuaternion(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfQuaternion-UnityEngine-Quaternion[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfQuaternion(UnityEngine.Quaternion[])')
  - [ConvertHalfVector2(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector2-UnityEngine-Vector2- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector2(UnityEngine.Vector2)')
  - [ConvertHalfVector2s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector2s-UnityEngine-Vector2[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector2s(UnityEngine.Vector2[])')
  - [ConvertHalfVector3(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector3-UnityEngine-Vector3- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector3(UnityEngine.Vector3)')
  - [ConvertHalfVector3(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector3-UnityEngine-Vector3[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector3(UnityEngine.Vector3[])')
  - [ConvertHalfVector4(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector4-UnityEngine-Vector4- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector4(UnityEngine.Vector4)')
  - [ConvertHalfVector4(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector4-UnityEngine-Vector4[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertHalfVector4(UnityEngine.Vector4[])')
  - [ConvertInt16(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt16-System-Int16- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt16(System.Int16)')
  - [ConvertInt16s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt16s-System-Int16[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt16s(System.Int16[])')
  - [ConvertInt32(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt32-System-Int32- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt32(System.Int32)')
  - [ConvertInt32s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt32s-System-Int32[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt32s(System.Int32[])')
  - [ConvertInt64(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt64-System-Int64- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt64(System.Int64)')
  - [ConvertInt64s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt64s-System-Int64[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertInt64s(System.Int64[])')
  - [ConvertObject(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertObject-System-Object- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertObject(System.Object)')
  - [ConvertQuaternion(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertQuaternion-UnityEngine-Quaternion- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertQuaternion(UnityEngine.Quaternion)')
  - [ConvertQuaternions(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertQuaternions-UnityEngine-Quaternion[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertQuaternions(UnityEngine.Quaternion[])')
  - [ConvertSByte(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSByte-System-SByte- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertSByte(System.SByte)')
  - [ConvertSBytes(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSBytes-System-SByte[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertSBytes(System.SByte[])')
  - [ConvertSingle(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSingle-System-Single- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertSingle(System.Single)')
  - [ConvertSingles(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSingles-System-Single[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertSingles(System.Single[])')
  - [ConvertTimeSpan(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertTimeSpan-System-TimeSpan- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertTimeSpan(System.TimeSpan)')
  - [ConvertTimeSpans(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertTimeSpans-System-TimeSpan[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertTimeSpans(System.TimeSpan[])')
  - [ConvertUInt16(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt16-System-UInt16- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt16(System.UInt16)')
  - [ConvertUInt16s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt16s-System-UInt16[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt16s(System.UInt16[])')
  - [ConvertUInt32(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt32-System-UInt32- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt32(System.UInt32)')
  - [ConvertUInt32s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt32s-System-UInt32[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt32s(System.UInt32[])')
  - [ConvertUInt64(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt64-System-UInt64- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt64(System.UInt64)')
  - [ConvertUInt64s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt64s-System-UInt64[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUInt64s(System.UInt64[])')
  - [ConvertUTF8String(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUTF8String-System-String- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUTF8String(System.String)')
  - [ConvertUTF8String(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUTF8String-System-String[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertUTF8String(System.String[])')
  - [ConvertVector2(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector2-UnityEngine-Vector2- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector2(UnityEngine.Vector2)')
  - [ConvertVector2s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector2s-UnityEngine-Vector2[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector2s(UnityEngine.Vector2[])')
  - [ConvertVector3(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector3-UnityEngine-Vector3- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector3(UnityEngine.Vector3)')
  - [ConvertVector3s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector3s-UnityEngine-Vector3[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector3s(UnityEngine.Vector3[])')
  - [ConvertVector4(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector4-UnityEngine-Vector4- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector4(UnityEngine.Vector4)')
  - [ConvertVector4s(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector4s-UnityEngine-Vector4[]- 'Joshf67.ServerConnector.Packing.ByteConverter.ConvertVector4s(UnityEngine.Vector4[])')
  - [GetPackingType(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-GetPackingType-System-Object- 'Joshf67.ServerConnector.Packing.ByteConverter.GetPackingType(System.Object)')
  - [GetPackingType(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-GetPackingType-VRC-SDK3-Data-DataToken- 'Joshf67.ServerConnector.Packing.ByteConverter.GetPackingType(VRC.SDK3.Data.DataToken)')
  - [ReturnDataTokenValueAsObject(value)](#M-Joshf67-ServerConnector-Packing-ByteConverter-ReturnDataTokenValueAsObject-VRC-SDK3-Data-DataToken- 'Joshf67.ServerConnector.Packing.ByteConverter.ReturnDataTokenValueAsObject(VRC.SDK3.Data.DataToken)')
- [Connector](#T-Joshf67-ServerConnector-Connector 'Joshf67.ServerConnector.Connector')
  - [CONNECTION_RETRY_RATE](#F-Joshf67-ServerConnector-Connector-CONNECTION_RETRY_RATE 'Joshf67.ServerConnector.Connector.CONNECTION_RETRY_RATE')
  - [CONNECTION_TIMEOUT_RATE](#F-Joshf67-ServerConnector-Connector-CONNECTION_TIMEOUT_RATE 'Joshf67.ServerConnector.Connector.CONNECTION_TIMEOUT_RATE')
  - [URLLookup](#F-Joshf67-ServerConnector-Connector-URLLookup 'Joshf67.ServerConnector.Connector.URLLookup')
  - [currentMessageIndex](#F-Joshf67-ServerConnector-Connector-currentMessageIndex 'Joshf67.ServerConnector.Connector.currentMessageIndex')
  - [currentlySelectedURL](#F-Joshf67-ServerConnector-Connector-currentlySelectedURL 'Joshf67.ServerConnector.Connector.currentlySelectedURL')
  - [imageDownloader](#F-Joshf67-ServerConnector-Connector-imageDownloader 'Joshf67.ServerConnector.Connector.imageDownloader')
  - [imageDownloaderListener](#F-Joshf67-ServerConnector-Connector-imageDownloaderListener 'Joshf67.ServerConnector.Connector.imageDownloaderListener')
  - [imageRequestTimeout](#F-Joshf67-ServerConnector-Connector-imageRequestTimeout 'Joshf67.ServerConnector.Connector.imageRequestTimeout')
  - [messageBuffer](#F-Joshf67-ServerConnector-Connector-messageBuffer 'Joshf67.ServerConnector.Connector.messageBuffer')
  - [messageTypeSize](#F-Joshf67-ServerConnector-Connector-messageTypeSize 'Joshf67.ServerConnector.Connector.messageTypeSize')
  - [packingMessageBitSize](#F-Joshf67-ServerConnector-Connector-packingMessageBitSize 'Joshf67.ServerConnector.Connector.packingMessageBitSize')
  - [sendingImageMessage](#F-Joshf67-ServerConnector-Connector-sendingImageMessage 'Joshf67.ServerConnector.Connector.sendingImageMessage')
  - [sendingStringMessage](#F-Joshf67-ServerConnector-Connector-sendingStringMessage 'Joshf67.ServerConnector.Connector.sendingStringMessage')
  - [stringDownloaderListener](#F-Joshf67-ServerConnector-Connector-stringDownloaderListener 'Joshf67.ServerConnector.Connector.stringDownloaderListener')
  - [stringRequestTimeout](#F-Joshf67-ServerConnector-Connector-stringRequestTimeout 'Joshf67.ServerConnector.Connector.stringRequestTimeout')
  - [AddMessageToBuffer(message)](#M-Joshf67-ServerConnector-Connector-AddMessageToBuffer-System-Int32- 'Joshf67.ServerConnector.Connector.AddMessageToBuffer(System.Int32)')
  - [AddMessagesToBuffer(messages)](#M-Joshf67-ServerConnector-Connector-AddMessagesToBuffer-VRC-SDK3-Data-DataList- 'Joshf67.ServerConnector.Connector.AddMessagesToBuffer(VRC.SDK3.Data.DataList)')
  - [HandleMessage(response)](#M-Joshf67-ServerConnector-Connector-HandleMessage-System-String- 'Joshf67.ServerConnector.Connector.HandleMessage(System.String)')
  - [IncrementMessage()](#M-Joshf67-ServerConnector-Connector-IncrementMessage 'Joshf67.ServerConnector.Connector.IncrementMessage')
  - [ManagerStart()](#M-Joshf67-ServerConnector-Connector-ManagerStart 'Joshf67.ServerConnector.Connector.ManagerStart')
  - [ManagerUpdate()](#M-Joshf67-ServerConnector-Connector-ManagerUpdate 'Joshf67.ServerConnector.Connector.ManagerUpdate')
  - [ReadyToSendMessage()](#M-Joshf67-ServerConnector-Connector-ReadyToSendMessage 'Joshf67.ServerConnector.Connector.ReadyToSendMessage')
  - [SelectMessage()](#M-Joshf67-ServerConnector-Connector-SelectMessage 'Joshf67.ServerConnector.Connector.SelectMessage')
  - [SelectMessengerType()](#M-Joshf67-ServerConnector-Connector-SelectMessengerType 'Joshf67.ServerConnector.Connector.SelectMessengerType')
  - [SendMessage()](#M-Joshf67-ServerConnector-Connector-SendMessage 'Joshf67.ServerConnector.Connector.SendMessage')
  - [Start()](#M-Joshf67-ServerConnector-Connector-Start 'Joshf67.ServerConnector.Connector.Start')
  - [Update()](#M-Joshf67-ServerConnector-Connector-Update 'Joshf67.ServerConnector.Connector.Update')
  - [UpdateImageDownloader()](#M-Joshf67-ServerConnector-Connector-UpdateImageDownloader 'Joshf67.ServerConnector.Connector.UpdateImageDownloader')
  - [UpdateStringDownloader()](#M-Joshf67-ServerConnector-Connector-UpdateStringDownloader 'Joshf67.ServerConnector.Connector.UpdateStringDownloader')
- [ConnectorMessageType](#T-Joshf67-ServerConnector-ConnectorMessageType 'Joshf67.ServerConnector.ConnectorMessageType')
  - [AccountCreation](#F-Joshf67-ServerConnector-ConnectorMessageType-AccountCreation 'Joshf67.ServerConnector.ConnectorMessageType.AccountCreation')
  - [AcknowledgeMessage](#F-Joshf67-ServerConnector-ConnectorMessageType-AcknowledgeMessage 'Joshf67.ServerConnector.ConnectorMessageType.AcknowledgeMessage')
  - [GeneralMessage](#F-Joshf67-ServerConnector-ConnectorMessageType-GeneralMessage 'Joshf67.ServerConnector.ConnectorMessageType.GeneralMessage')
  - [Invalid](#F-Joshf67-ServerConnector-ConnectorMessageType-Invalid 'Joshf67.ServerConnector.ConnectorMessageType.Invalid')
  - [Login](#F-Joshf67-ServerConnector-ConnectorMessageType-Login 'Joshf67.ServerConnector.ConnectorMessageType.Login')
  - [MessageFinished](#F-Joshf67-ServerConnector-ConnectorMessageType-MessageFinished 'Joshf67.ServerConnector.ConnectorMessageType.MessageFinished')
  - [ModifyItem](#F-Joshf67-ServerConnector-ConnectorMessageType-ModifyItem 'Joshf67.ServerConnector.ConnectorMessageType.ModifyItem')
- [ConnectorUrlTool](#T-Joshf67-ServerConnector-Downloader-ConnectorUrlTool 'Joshf67.ServerConnector.Downloader.ConnectorUrlTool')
  - [urls](#F-Joshf67-ServerConnector-Downloader-ConnectorUrlTool-urls 'Joshf67.ServerConnector.Downloader.ConnectorUrlTool.urls')
  - [ConvertMessageToVRCUrl(input)](#M-Joshf67-ServerConnector-Downloader-ConnectorUrlTool-ConvertMessageToVRCUrl-System-Int32- 'Joshf67.ServerConnector.Downloader.ConnectorUrlTool.ConvertMessageToVRCUrl(System.Int32)')
- [ConnectorUrlToolEditor](#T-Joshf67-ServerConnector-Editors-ConnectorUrlToolEditor 'Joshf67.ServerConnector.Editors.ConnectorUrlToolEditor')
  - [OnInspectorGUI()](#M-Joshf67-ServerConnector-Editors-ConnectorUrlToolEditor-OnInspectorGUI 'Joshf67.ServerConnector.Editors.ConnectorUrlToolEditor.OnInspectorGUI')
- [ConnectorUrlToolManager](#T-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager 'Joshf67.ServerConnector.Downloader.ConnectorUrlToolManager')
  - [urlCollections](#F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlCollections 'Joshf67.ServerConnector.Downloader.ConnectorUrlToolManager.urlCollections')
  - [urlCount](#F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlCount 'Joshf67.ServerConnector.Downloader.ConnectorUrlToolManager.urlCount')
  - [urlPrefix](#F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlPrefix 'Joshf67.ServerConnector.Downloader.ConnectorUrlToolManager.urlPrefix')
  - [ConvertMessageToVRCUrl(input)](#M-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-ConvertMessageToVRCUrl-System-Int32- 'Joshf67.ServerConnector.Downloader.ConnectorUrlToolManager.ConvertMessageToVRCUrl(System.Int32)')
- [ConnectorUrlToolManagerEditor](#T-Joshf67-ServerConnector-Editors-ConnectorUrlToolManagerEditor 'Joshf67.ServerConnector.Editors.ConnectorUrlToolManagerEditor')
  - [OnInspectorGUI()](#M-Joshf67-ServerConnector-Editors-ConnectorUrlToolManagerEditor-OnInspectorGUI 'Joshf67.ServerConnector.Editors.ConnectorUrlToolManagerEditor.OnInspectorGUI')
- [DevelopmentManager](#T-Joshf67-ServerConnector-Development-DevelopmentManager 'Joshf67.ServerConnector.Development.DevelopmentManager')
  - [ByteConverterMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-ByteConverterMode 'Joshf67.ServerConnector.Development.DevelopmentManager.ByteConverterMode')
  - [ConnectorMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-ConnectorMode 'Joshf67.ServerConnector.Development.DevelopmentManager.ConnectorMode')
  - [ImageListenerMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-ImageListenerMode 'Joshf67.ServerConnector.Development.DevelopmentManager.ImageListenerMode')
  - [MessagePackerMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-MessagePackerMode 'Joshf67.ServerConnector.Development.DevelopmentManager.MessagePackerMode')
  - [SchemaMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-SchemaMode 'Joshf67.ServerConnector.Development.DevelopmentManager.SchemaMode')
  - [ServerResponseMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-ServerResponseMode 'Joshf67.ServerConnector.Development.DevelopmentManager.ServerResponseMode')
  - [StringListenerMode](#F-Joshf67-ServerConnector-Development-DevelopmentManager-StringListenerMode 'Joshf67.ServerConnector.Development.DevelopmentManager.StringListenerMode')
  - [IsByteConverterEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsByteConverterEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsByteConverterEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsConnectorEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsConnectorEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsConnectorEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsEnabled(requested,actual)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsEnabled-Joshf67-ServerConnector-Development-DevelopmentMode,Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsEnabled(Joshf67.ServerConnector.Development.DevelopmentMode,Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsImageListenerEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsImageListenerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsImageListenerEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsMessagePackerEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsMessagePackerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsMessagePackerEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsSchemaEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsSchemaEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsSchemaEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsServerResponseEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsServerResponseEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsServerResponseEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
  - [IsStringListenerEnabled(mode)](#M-Joshf67-ServerConnector-Development-DevelopmentManager-IsStringListenerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode- 'Joshf67.ServerConnector.Development.DevelopmentManager.IsStringListenerEnabled(Joshf67.ServerConnector.Development.DevelopmentMode)')
- [DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode')
  - [Advanced](#F-Joshf67-ServerConnector-Development-DevelopmentMode-Advanced 'Joshf67.ServerConnector.Development.DevelopmentMode.Advanced')
  - [All](#F-Joshf67-ServerConnector-Development-DevelopmentMode-All 'Joshf67.ServerConnector.Development.DevelopmentMode.All')
  - [Basic](#F-Joshf67-ServerConnector-Development-DevelopmentMode-Basic 'Joshf67.ServerConnector.Development.DevelopmentMode.Basic')
  - [None](#F-Joshf67-ServerConnector-Development-DevelopmentMode-None 'Joshf67.ServerConnector.Development.DevelopmentMode.None')
  - [Warning](#F-Joshf67-ServerConnector-Development-DevelopmentMode-Warning 'Joshf67.ServerConnector.Development.DevelopmentMode.Warning')
- [DownloaderMessageStatus](#T-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus')
  - [Awaiting_Request](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Awaiting_Request 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Awaiting_Request')
  - [Failed_To_Send](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Failed_To_Send 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Failed_To_Send')
  - [Message_Sent](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Message_Sent 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Message_Sent')
  - [Request_Error](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Request_Error 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Request_Error')
  - [Server_Error](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Server_Error 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Server_Error')
  - [Type_Fail](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Type_Fail 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Type_Fail')
  - [Unexpected_Request](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Unexpected_Request 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.Unexpected_Request')
  - [User_Not_Logged_In](#F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-User_Not_Logged_In 'Joshf67.ServerConnector.Downloader.DownloaderMessageStatus.User_Not_Logged_In')
- [GenerateConnectorUrlsTool](#T-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool 'Joshf67.ServerConnector.Editors.GenerateConnectorUrlsTool')
  - [GenerateURLs(urlObject,urlsToGenerate,startingURL)](#M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-GenerateURLs-UnityEngine-GameObject,System-Int32,System-String- 'Joshf67.ServerConnector.Editors.GenerateConnectorUrlsTool.GenerateURLs(UnityEngine.GameObject,System.Int32,System.String)')
  - [HideWindow()](#M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-HideWindow 'Joshf67.ServerConnector.Editors.GenerateConnectorUrlsTool.HideWindow')
  - [OnGUI()](#M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-OnGUI 'Joshf67.ServerConnector.Editors.GenerateConnectorUrlsTool.OnGUI')
  - [ShowWindow()](#M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-ShowWindow 'Joshf67.ServerConnector.Editors.GenerateConnectorUrlsTool.ShowWindow')
- [ImageDownloaderListener](#T-Joshf67-ServerConnector-Downloader-ImageDownloaderListener 'Joshf67.ServerConnector.Downloader.ImageDownloaderListener')
  - [DownloaderStatus](#F-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-DownloaderStatus 'Joshf67.ServerConnector.Downloader.ImageDownloaderListener.DownloaderStatus')
  - [OnImageLoadError(result)](#M-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-OnImageLoadError-VRC-SDK3-Image-IVRCImageDownload- 'Joshf67.ServerConnector.Downloader.ImageDownloaderListener.OnImageLoadError(VRC.SDK3.Image.IVRCImageDownload)')
  - [OnImageLoadSuccess(result)](#M-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-OnImageLoadSuccess-VRC-SDK3-Image-IVRCImageDownload- 'Joshf67.ServerConnector.Downloader.ImageDownloaderListener.OnImageLoadSuccess(VRC.SDK3.Image.IVRCImageDownload)')
- [MessagePacker](#T-Joshf67-ServerConnector-Packing-MessagePacker 'Joshf67.ServerConnector.Packing.MessagePacker')
  - [AddMessageBits(packedChunks,bits,bitCount,chunkSize,currentChunk,chunkRemainingBits)](#M-Joshf67-ServerConnector-Packing-MessagePacker-AddMessageBits-VRC-SDK3-Data-DataList@,System-Int32,System-Int32,System-Byte,System-Int32@,System-Int32@- 'Joshf67.ServerConnector.Packing.MessagePacker.AddMessageBits(VRC.SDK3.Data.DataList@,System.Int32,System.Int32,System.Byte,System.Int32@,System.Int32@)')
  - [CompressMessage(message,messageBytes,bitsToUse,packingType)](#M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataToken,VRC-SDK3-Data-DataList,System-Int32,System-Int32- 'Joshf67.ServerConnector.Packing.MessagePacker.CompressMessage(VRC.SDK3.Data.DataToken,VRC.SDK3.Data.DataList,System.Int32,System.Int32)')
  - [CompressMessage(message,bitsToUse,packingType)](#M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataList,System-Int32,System-Int32- 'Joshf67.ServerConnector.Packing.MessagePacker.CompressMessage(VRC.SDK3.Data.DataList,System.Int32,System.Int32)')
  - [CompressMessage(message,bitsToUse,packingType)](#M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-System-Object,System-Int32,System-Int32- 'Joshf67.ServerConnector.Packing.MessagePacker.CompressMessage(System.Object,System.Int32,System.Int32)')
  - [CompressMessage(message,bitsToUse,packingType)](#M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataToken,System-Int32,System-Int32- 'Joshf67.ServerConnector.Packing.MessagePacker.CompressMessage(VRC.SDK3.Data.DataToken,System.Int32,System.Int32)')
  - [IsCompressedMessage(message,logAsWarning)](#M-Joshf67-ServerConnector-Packing-MessagePacker-IsCompressedMessage-System-Object,System-Boolean- 'Joshf67.ServerConnector.Packing.MessagePacker.IsCompressedMessage(System.Object,System.Boolean)')
  - [IsCompressedMessage(message,logAsWarning)](#M-Joshf67-ServerConnector-Packing-MessagePacker-IsCompressedMessage-VRC-SDK3-Data-DataDictionary,System-Boolean- 'Joshf67.ServerConnector.Packing.MessagePacker.IsCompressedMessage(VRC.SDK3.Data.DataDictionary,System.Boolean)')
  - [PackMessageBytesToURL(message,messageType,packedMessageBitSize,messageTypeSize)](#M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-System-Object,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte- 'Joshf67.ServerConnector.Packing.MessagePacker.PackMessageBytesToURL(System.Object,Joshf67.ServerConnector.ConnectorMessageType,System.Byte,System.Byte)')
  - [PackMessageBytesToURL(message,messageType,packedMessageBitSize,messageTypeSize)](#M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-VRC-SDK3-Data-DataToken,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte- 'Joshf67.ServerConnector.Packing.MessagePacker.PackMessageBytesToURL(VRC.SDK3.Data.DataToken,Joshf67.ServerConnector.ConnectorMessageType,System.Byte,System.Byte)')
  - [PackMessageBytesToURL(messages,messageType,packedMessageBitSize,messageTypeSize)](#M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-VRC-SDK3-Data-DataList,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte- 'Joshf67.ServerConnector.Packing.MessagePacker.PackMessageBytesToURL(VRC.SDK3.Data.DataList,Joshf67.ServerConnector.ConnectorMessageType,System.Byte,System.Byte)')
- [PackingType](#T-Joshf67-ServerConnector-Packing-PackingType 'Joshf67.ServerConnector.Packing.PackingType')
  - [BigEndian](#F-Joshf67-ServerConnector-Packing-PackingType-BigEndian 'Joshf67.ServerConnector.Packing.PackingType.BigEndian')
  - [LittleEndian](#F-Joshf67-ServerConnector-Packing-PackingType-LittleEndian 'Joshf67.ServerConnector.Packing.PackingType.LittleEndian')
  - [None](#F-Joshf67-ServerConnector-Packing-PackingType-None 'Joshf67.ServerConnector.Packing.PackingType.None')
  - [Sequential](#F-Joshf67-ServerConnector-Packing-PackingType-Sequential 'Joshf67.ServerConnector.Packing.PackingType.Sequential')
- [ServerConnectorTestSuit](#T-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit 'Joshf67.ServerConnector.Development.Tests.ServerConnectorTestSuit')
  - [CompareMessagePackerResults(testName,packedResults,expectedResults)](#M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-CompareMessagePackerResults-System-String,VRC-SDK3-Data-DataList,VRC-SDK3-Data-DataList- 'Joshf67.ServerConnector.Development.Tests.ServerConnectorTestSuit.CompareMessagePackerResults(System.String,VRC.SDK3.Data.DataList,VRC.SDK3.Data.DataList)')
  - [LogTestFail(testName,errors)](#M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-LogTestFail-System-String,VRC-SDK3-Data-DataList- 'Joshf67.ServerConnector.Development.Tests.ServerConnectorTestSuit.LogTestFail(System.String,VRC.SDK3.Data.DataList)')
  - [RunTests()](#M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-RunTests 'Joshf67.ServerConnector.Development.Tests.ServerConnectorTestSuit.RunTests')
  - [TestMessagePacker()](#M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-TestMessagePacker 'Joshf67.ServerConnector.Development.Tests.ServerConnectorTestSuit.TestMessagePacker')
- [ServerResponse](#T-Joshf67-ServerConnector-Server-ServerResponse 'Joshf67.ServerConnector.Server.ServerResponse')
  - [_content](#F-Joshf67-ServerConnector-Server-ServerResponse-_content 'Joshf67.ServerConnector.Server.ServerResponse._content')
  - [_response](#F-Joshf67-ServerConnector-Server-ServerResponse-_response 'Joshf67.ServerConnector.Server.ServerResponse._response')
  - [_type](#F-Joshf67-ServerConnector-Server-ServerResponse-_type 'Joshf67.ServerConnector.Server.ServerResponse._type')
  - [Content](#P-Joshf67-ServerConnector-Server-ServerResponse-Content 'Joshf67.ServerConnector.Server.ServerResponse.Content')
  - [Response](#P-Joshf67-ServerConnector-Server-ServerResponse-Response 'Joshf67.ServerConnector.Server.ServerResponse.Response')
  - [Type](#P-Joshf67-ServerConnector-Server-ServerResponse-Type 'Joshf67.ServerConnector.Server.ServerResponse.Type')
  - [GetMessageContent(response)](#M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageContent-System-String- 'Joshf67.ServerConnector.Server.ServerResponse.GetMessageContent(System.String)')
  - [GetMessageContent(response)](#M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageContent-VRC-SDK3-Data-DataDictionary- 'Joshf67.ServerConnector.Server.ServerResponse.GetMessageContent(VRC.SDK3.Data.DataDictionary)')
  - [GetMessageType(response)](#M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageType-System-String- 'Joshf67.ServerConnector.Server.ServerResponse.GetMessageType(System.String)')
  - [GetMessageType(response)](#M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageType-VRC-SDK3-Data-DataDictionary- 'Joshf67.ServerConnector.Server.ServerResponse.GetMessageType(VRC.SDK3.Data.DataDictionary)')
  - [HandleResponse(response,HandleResult)](#M-Joshf67-ServerConnector-Server-ServerResponse-HandleResponse-VRC-SDK3-Data-DataDictionary,VRC-SDK3-Data-DataToken@- 'Joshf67.ServerConnector.Server.ServerResponse.HandleResponse(VRC.SDK3.Data.DataDictionary,VRC.SDK3.Data.DataToken@)')
  - [LogServerResponse(response)](#M-Joshf67-ServerConnector-Server-ServerResponse-LogServerResponse-VRC-SDK3-Data-DataToken- 'Joshf67.ServerConnector.Server.ServerResponse.LogServerResponse(VRC.SDK3.Data.DataToken)')
  - [LogServerResponse(indentLevel,recusrionStack)](#M-Joshf67-ServerConnector-Server-ServerResponse-LogServerResponse-System-Int32,VRC-SDK3-Data-DataList@- 'Joshf67.ServerConnector.Server.ServerResponse.LogServerResponse(System.Int32,VRC.SDK3.Data.DataList@)')
  - [Parse(message,HandleResult)](#M-Joshf67-ServerConnector-Server-ServerResponse-Parse-System-String,VRC-SDK3-Data-DataToken@- 'Joshf67.ServerConnector.Server.ServerResponse.Parse(System.String,VRC.SDK3.Data.DataToken@)')
  - [ParseInitialResponse(message,response)](#M-Joshf67-ServerConnector-Server-ServerResponse-ParseInitialResponse-System-String,VRC-SDK3-Data-DataDictionary@- 'Joshf67.ServerConnector.Server.ServerResponse.ParseInitialResponse(System.String,VRC.SDK3.Data.DataDictionary@)')
  - [ParseWithoutHandling(message)](#M-Joshf67-ServerConnector-Server-ServerResponse-ParseWithoutHandling-System-String- 'Joshf67.ServerConnector.Server.ServerResponse.ParseWithoutHandling(System.String)')
  - [ParseWithoutResult(message)](#M-Joshf67-ServerConnector-Server-ServerResponse-ParseWithoutResult-System-String- 'Joshf67.ServerConnector.Server.ServerResponse.ParseWithoutResult(System.String)')
- [ServerResponseType](#T-Joshf67-ServerConnector-Server-ServerResponseType 'Joshf67.ServerConnector.Server.ServerResponseType')
  - [Account_Creation_Complete](#F-Joshf67-ServerConnector-Server-ServerResponseType-Account_Creation_Complete 'Joshf67.ServerConnector.Server.ServerResponseType.Account_Creation_Complete')
  - [Added_Item](#F-Joshf67-ServerConnector-Server-ServerResponseType-Added_Item 'Joshf67.ServerConnector.Server.ServerResponseType.Added_Item')
  - [Failed](#F-Joshf67-ServerConnector-Server-ServerResponseType-Failed 'Joshf67.ServerConnector.Server.ServerResponseType.Failed')
  - [Failed_To_Parse](#F-Joshf67-ServerConnector-Server-ServerResponseType-Failed_To_Parse 'Joshf67.ServerConnector.Server.ServerResponseType.Failed_To_Parse')
  - [Item_Updated](#F-Joshf67-ServerConnector-Server-ServerResponseType-Item_Updated 'Joshf67.ServerConnector.Server.ServerResponseType.Item_Updated')
  - [Login_Complete](#F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Complete 'Joshf67.ServerConnector.Server.ServerResponseType.Login_Complete')
  - [Login_Failed](#F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Failed 'Joshf67.ServerConnector.Server.ServerResponseType.Login_Failed')
  - [Login_Updated](#F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Updated 'Joshf67.ServerConnector.Server.ServerResponseType.Login_Updated')
  - [None](#F-Joshf67-ServerConnector-Server-ServerResponseType-None 'Joshf67.ServerConnector.Server.ServerResponseType.None')
  - [Removed_Item](#F-Joshf67-ServerConnector-Server-ServerResponseType-Removed_Item 'Joshf67.ServerConnector.Server.ServerResponseType.Removed_Item')
  - [Server_Error](#F-Joshf67-ServerConnector-Server-ServerResponseType-Server_Error 'Joshf67.ServerConnector.Server.ServerResponseType.Server_Error')
  - [Succeeded](#F-Joshf67-ServerConnector-Server-ServerResponseType-Succeeded 'Joshf67.ServerConnector.Server.ServerResponseType.Succeeded')
  - [Type_Fail](#F-Joshf67-ServerConnector-Server-ServerResponseType-Type_Fail 'Joshf67.ServerConnector.Server.ServerResponseType.Type_Fail')
  - [Unexpected_Request](#F-Joshf67-ServerConnector-Server-ServerResponseType-Unexpected_Request 'Joshf67.ServerConnector.Server.ServerResponseType.Unexpected_Request')
  - [User_Not_Logged_In](#F-Joshf67-ServerConnector-Server-ServerResponseType-User_Not_Logged_In 'Joshf67.ServerConnector.Server.ServerResponseType.User_Not_Logged_In')
- [StringDownloaderListener](#T-Joshf67-ServerConnector-Downloader-StringDownloaderListener 'Joshf67.ServerConnector.Downloader.StringDownloaderListener')
  - [DownloaderStatus](#F-Joshf67-ServerConnector-Downloader-StringDownloaderListener-DownloaderStatus 'Joshf67.ServerConnector.Downloader.StringDownloaderListener.DownloaderStatus')
  - [requestResult](#F-Joshf67-ServerConnector-Downloader-StringDownloaderListener-requestResult 'Joshf67.ServerConnector.Downloader.StringDownloaderListener.requestResult')
  - [RequestResult](#P-Joshf67-ServerConnector-Downloader-StringDownloaderListener-RequestResult 'Joshf67.ServerConnector.Downloader.StringDownloaderListener.RequestResult')
  - [OnStringLoadError(result)](#M-Joshf67-ServerConnector-Downloader-StringDownloaderListener-OnStringLoadError-VRC-SDK3-StringLoading-IVRCStringDownload- 'Joshf67.ServerConnector.Downloader.StringDownloaderListener.OnStringLoadError(VRC.SDK3.StringLoading.IVRCStringDownload)')
  - [OnStringLoadSuccess(result)](#M-Joshf67-ServerConnector-Downloader-StringDownloaderListener-OnStringLoadSuccess-VRC-SDK3-StringLoading-IVRCStringDownload- 'Joshf67.ServerConnector.Downloader.StringDownloaderListener.OnStringLoadSuccess(VRC.SDK3.StringLoading.IVRCStringDownload)')

<a name='T-Joshf67-ServerConnector-Packing-ByteConverter'></a>
## ByteConverter `type`

##### Namespace

Joshf67.ServerConnector.Packing

##### Summary

This class is a one-way converter to byte arrays, it doesn't not have a way to revert this
This class is not optimized with generic objects so use DataTokens due to using typeof search which means we can't use switches because it's not const
This is class is a combination of two different methods of converting to make generating server requests easier.

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertASCIIString-System-String-'></a>
### ConvertASCIIString(value) `method`

##### Summary

Convert a ASCII string to a DataList Byte Array

##### Returns

A DataList Byte Array with the same length as the string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ASCII String to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertASCIIStrings-System-String[]-'></a>
### ConvertASCIIStrings(value) `method`

##### Summary

Convert ASCII strings to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The ASCII strings to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBool-System-Boolean-'></a>
### ConvertBool(value) `method`

##### Summary

Convert a Boolean to a DataList Byte Array

##### Returns

A single DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | The boolean to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBools-System-Boolean[]-'></a>
### ConvertBools(value) `method`

##### Summary

Convert Booleans to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Boolean[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean[] 'System.Boolean[]') | The boolean to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertByte-System-Byte-'></a>
### ConvertByte(value) `method`

##### Summary

Convert a Byte to a DataList Byte Array

##### Returns

A single DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The boolean to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertBytes-System-Byte[]-'></a>
### ConvertBytes(value) `method`

##### Summary

Convert bytes to a DataList Byte Array

##### Returns

A DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The byte array to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertChar-System-Char-'></a>
### ConvertChar(value) `method`

##### Summary

Convert a Char to a DataList Byte Array

##### Returns

A 2 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The char to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertChars-System-Char[]-'></a>
### ConvertChars(value) `method`

##### Summary

Convert Chars to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Char[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char[] 'System.Char[]') | The chars to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor-UnityEngine-Color-'></a>
### ConvertColor(value) `method`

##### Summary

Convert a Color to a DataList Byte Array

##### Returns

A 4 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Color](#T-UnityEngine-Color 'UnityEngine.Color') | The Color to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor32-UnityEngine-Color32-'></a>
### ConvertColor32(value) `method`

##### Summary

Convert a Color32 to a DataList Byte Array

##### Returns

A 4 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Color32](#T-UnityEngine-Color32 'UnityEngine.Color32') | The Color32 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColor32s-UnityEngine-Color32[]-'></a>
### ConvertColor32s(value) `method`

##### Summary

Convert Color32s to a DataList Byte Array

##### Returns

A DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Color32[]](#T-UnityEngine-Color32[] 'UnityEngine.Color32[]') | The Color32s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertColors-UnityEngine-Color[]-'></a>
### ConvertColors(value) `method`

##### Summary

Convert Colors to a DataList Byte Array

##### Returns

A DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Color[]](#T-UnityEngine-Color[] 'UnityEngine.Color[]') | The Colors to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataDictionary-VRC-SDK3-Data-DataDictionary-'></a>
### ConvertDataDictionary(value) `method`

##### Summary

Convert a DataDictionary to a DataList Byte Array

##### Returns

A single DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [VRC.SDK3.Data.DataDictionary](#T-VRC-SDK3-Data-DataDictionary 'VRC.SDK3.Data.DataDictionary') | The DataDictionary to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataList-VRC-SDK3-Data-DataList-'></a>
### ConvertDataList(value) `method`

##### Summary

Convert a DataList to a DataList Byte Array

##### Returns

A single DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The DataList to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDataToken-VRC-SDK3-Data-DataToken-'></a>
### ConvertDataToken(value) `method`

##### Summary

Convert any DataToken type into their byte array equivilent

##### Returns

A DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The value to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDateTime-System-DateTime-'></a>
### ConvertDateTime(value) `method`

##### Summary

Convert a DateTime to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The DateTime to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDateTimes-System-DateTime[]-'></a>
### ConvertDateTimes(value) `method`

##### Summary

Convert DateTimes to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.DateTime[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime[] 'System.DateTime[]') | The DateTimes to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDecimal-System-Decimal-'></a>
### ConvertDecimal(value) `method`

##### Summary

Convert a Decimal floating-point to a DataList Byte Array

##### Returns

A 16 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') | The Decimal floating-point to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertDecimals-System-Decimal[]-'></a>
### ConvertDecimals(value) `method`

##### Summary

Convert Decimals to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Decimal[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal[] 'System.Decimal[]') | The Decimals to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertGUID-System-Guid-'></a>
### ConvertGUID(value) `method`

##### Summary

Convert a Guid to a DataList Byte Array

##### Returns

A 16 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The Guid to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertGUIDs-System-Guid[]-'></a>
### ConvertGUIDs(value) `method`

##### Summary

Convert Guids to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Guid[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid[] 'System.Guid[]') | The Guids to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalf-System-Single-'></a>
### ConvertHalf(value) `method`

##### Summary

Convert a half-precision floating-point to a DataList Byte Array

##### Returns

A 2 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Single](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Single 'System.Single') | The half-precision floating-point to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalf-System-Single[]-'></a>
### ConvertHalf(value) `method`

##### Summary

Convert half floats to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Single[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Single[] 'System.Single[]') | The half floats to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfQuaternion-UnityEngine-Quaternion-'></a>
### ConvertHalfQuaternion(value) `method`

##### Summary

Convert a half Quaternion to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Quaternion](#T-UnityEngine-Quaternion 'UnityEngine.Quaternion') | The Vector4 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfQuaternion-UnityEngine-Quaternion[]-'></a>
### ConvertHalfQuaternion(value) `method`

##### Summary

Convert half Quaternions to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Quaternion[]](#T-UnityEngine-Quaternion[] 'UnityEngine.Quaternion[]') | The half Quaternions to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector2-UnityEngine-Vector2-'></a>
### ConvertHalfVector2(value) `method`

##### Summary

Convert a half Vector2 to a DataList Byte Array

##### Returns

A 2 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector2](#T-UnityEngine-Vector2 'UnityEngine.Vector2') | The Vector2 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector2s-UnityEngine-Vector2[]-'></a>
### ConvertHalfVector2s(value) `method`

##### Summary

Convert half Vector2s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector2[]](#T-UnityEngine-Vector2[] 'UnityEngine.Vector2[]') | The half Vector2s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector3-UnityEngine-Vector3-'></a>
### ConvertHalfVector3(value) `method`

##### Summary

Convert a half Vector3 to a DataList Byte Array

##### Returns

A 6 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector3](#T-UnityEngine-Vector3 'UnityEngine.Vector3') | The Vector3 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector3-UnityEngine-Vector3[]-'></a>
### ConvertHalfVector3(value) `method`

##### Summary

Convert half Vector3s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector3[]](#T-UnityEngine-Vector3[] 'UnityEngine.Vector3[]') | The half Vector3s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector4-UnityEngine-Vector4-'></a>
### ConvertHalfVector4(value) `method`

##### Summary

Convert a half Vector4 to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector4](#T-UnityEngine-Vector4 'UnityEngine.Vector4') | The Vector4 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertHalfVector4-UnityEngine-Vector4[]-'></a>
### ConvertHalfVector4(value) `method`

##### Summary

Convert half Vector4s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector4[]](#T-UnityEngine-Vector4[] 'UnityEngine.Vector4[]') | The half Vector4s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt16-System-Int16-'></a>
### ConvertInt16(value) `method`

##### Summary

Convert a Int16 to a DataList Byte Array

##### Returns

A 2 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') | The Int16 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt16s-System-Int16[]-'></a>
### ConvertInt16s(value) `method`

##### Summary

Convert Int16s to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int16[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16[] 'System.Int16[]') | The Int16s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt32-System-Int32-'></a>
### ConvertInt32(value) `method`

##### Summary

Convert an Integer to a DataList Byte Array

##### Returns

A 4 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The Integer to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt32s-System-Int32[]-'></a>
### ConvertInt32s(value) `method`

##### Summary

Convert ints to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int32[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32[] 'System.Int32[]') | The ints to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt64-System-Int64-'></a>
### ConvertInt64(value) `method`

##### Summary

Convert a 64-bit Integer to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The Integer to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertInt64s-System-Int64[]-'></a>
### ConvertInt64s(value) `method`

##### Summary

Convert Int64s to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int64[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64[] 'System.Int64[]') | The Int64s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertObject-System-Object-'></a>
### ConvertObject(value) `method`

##### Summary

convert any standard/unity type excluding UTF based on typeof into a DataList of bytes

##### Returns

A DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The value to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertQuaternion-UnityEngine-Quaternion-'></a>
### ConvertQuaternion(value) `method`

##### Summary

Convert a Quaternion to a DataList Byte Array

##### Returns

A 16 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Quaternion](#T-UnityEngine-Quaternion 'UnityEngine.Quaternion') | The Vector4 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertQuaternions-UnityEngine-Quaternion[]-'></a>
### ConvertQuaternions(value) `method`

##### Summary

Convert Quaternions to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Quaternion[]](#T-UnityEngine-Quaternion[] 'UnityEngine.Quaternion[]') | The Quaternions to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSByte-System-SByte-'></a>
### ConvertSByte(value) `method`

##### Summary

Convert a SByte to a DataList Byte Array

##### Returns

A single DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.SByte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte 'System.SByte') | The SByte to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSBytes-System-SByte[]-'></a>
### ConvertSBytes(value) `method`

##### Summary

Convert SBytes to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.SByte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte[] 'System.SByte[]') | The SBytes to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSingle-System-Single-'></a>
### ConvertSingle(value) `method`

##### Summary

Convert a single-precision floating-point into a DataList Byte Array

##### Returns

A 4 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Single](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Single 'System.Single') | The single-precision floating-point to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertSingles-System-Single[]-'></a>
### ConvertSingles(value) `method`

##### Summary

Convert floats to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Single[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Single[] 'System.Single[]') | The floats to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertTimeSpan-System-TimeSpan-'></a>
### ConvertTimeSpan(value) `method`

##### Summary

Convert a TimeSpan to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The TimeSpan to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertTimeSpans-System-TimeSpan[]-'></a>
### ConvertTimeSpans(value) `method`

##### Summary

Convert TimeSpans to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.TimeSpan[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan[] 'System.TimeSpan[]') | The TimeSpans to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt16-System-UInt16-'></a>
### ConvertUInt16(value) `method`

##### Summary

Convert a UInt16 to a DataList Byte Array

##### Returns

A 2 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') | The UInt16 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt16s-System-UInt16[]-'></a>
### ConvertUInt16s(value) `method`

##### Summary

Convert UInt16s to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt16[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16[] 'System.UInt16[]') | The UInt16s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt32-System-UInt32-'></a>
### ConvertUInt32(value) `method`

##### Summary

Convert an Unsigned Integer to a DataList Byte Array

##### Returns

A 4 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The Unsigned Integer to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt32s-System-UInt32[]-'></a>
### ConvertUInt32s(value) `method`

##### Summary

Convert uints to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt32[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32[] 'System.UInt32[]') | The uints to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt64-System-UInt64-'></a>
### ConvertUInt64(value) `method`

##### Summary

Convert a 64-bit Unsigned Integer to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The Unsigned Integer to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUInt64s-System-UInt64[]-'></a>
### ConvertUInt64s(value) `method`

##### Summary

Convert UInt64 to a DataList Array

##### Returns

A DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.UInt64[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64[] 'System.UInt64[]') | The UInt64 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUTF8String-System-String-'></a>
### ConvertUTF8String(value) `method`

##### Summary

Convert a UTF8 string to a DataList Byte Array

##### Returns

A DataList Byte Array with the same length as the string or compressed length + 1

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UTF8 String to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertUTF8String-System-String[]-'></a>
### ConvertUTF8String(value) `method`

##### Summary

Convert UTF8 strings to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The UTF8 strings to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector2-UnityEngine-Vector2-'></a>
### ConvertVector2(value) `method`

##### Summary

Convert a Vector2 to a DataList Byte Array

##### Returns

A 8 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector2](#T-UnityEngine-Vector2 'UnityEngine.Vector2') | The Vector2 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector2s-UnityEngine-Vector2[]-'></a>
### ConvertVector2s(value) `method`

##### Summary

Convert Vector2s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector2[]](#T-UnityEngine-Vector2[] 'UnityEngine.Vector2[]') | The Vector2s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector3-UnityEngine-Vector3-'></a>
### ConvertVector3(value) `method`

##### Summary

Convert a Vector3 to a DataList Byte Array

##### Returns

A 12 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector3](#T-UnityEngine-Vector3 'UnityEngine.Vector3') | The Vector3 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector3s-UnityEngine-Vector3[]-'></a>
### ConvertVector3s(value) `method`

##### Summary

Convert Vector3s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector3[]](#T-UnityEngine-Vector3[] 'UnityEngine.Vector3[]') | The Vector3s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector4-UnityEngine-Vector4-'></a>
### ConvertVector4(value) `method`

##### Summary

Convert a Vector4 to a DataList Byte Array

##### Returns

A 16 DataList Byte Array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector4](#T-UnityEngine-Vector4 'UnityEngine.Vector4') | The Vector4 to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ConvertVector4s-UnityEngine-Vector4[]-'></a>
### ConvertVector4s(value) `method`

##### Summary

Convert Vector4s to a DataList Array

##### Returns

A single DataList containing the individual converted results

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [UnityEngine.Vector4[]](#T-UnityEngine-Vector4[] 'UnityEngine.Vector4[]') | The Vector4s to convert |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-GetPackingType-System-Object-'></a>
### GetPackingType(value) `method`

##### Summary

Returns the byte PackingType for a given type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to get the PackingType for |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-GetPackingType-VRC-SDK3-Data-DataToken-'></a>
### GetPackingType(value) `method`

##### Summary

Returns the byte PackingType for a given type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The data to get the PackingType for |

<a name='M-Joshf67-ServerConnector-Packing-ByteConverter-ReturnDataTokenValueAsObject-VRC-SDK3-Data-DataToken-'></a>
### ReturnDataTokenValueAsObject(value) `method`

##### Summary

Returns the value for a DataToken regardless of type as an object

##### Returns

object storing the DataToken value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The DataToken to get the value for |

<a name='T-Joshf67-ServerConnector-Connector'></a>
## Connector `type`

##### Namespace

Joshf67.ServerConnector

##### Summary

Abstract base class to enable easy connections to for servers

<a name='F-Joshf67-ServerConnector-Connector-CONNECTION_RETRY_RATE'></a>
### CONNECTION_RETRY_RATE `constants`

##### Summary

Used to retry a message if the server doesn't respond

<a name='F-Joshf67-ServerConnector-Connector-CONNECTION_TIMEOUT_RATE'></a>
### CONNECTION_TIMEOUT_RATE `constants`

##### Summary

Used to make sure only 1 message is used by each type every 5 seconds

<a name='F-Joshf67-ServerConnector-Connector-URLLookup'></a>
### URLLookup `constants`

##### Summary

Used to translate messages into URLs

<a name='F-Joshf67-ServerConnector-Connector-currentMessageIndex'></a>
### currentMessageIndex `constants`

##### Summary

The current message being sent

<a name='F-Joshf67-ServerConnector-Connector-currentlySelectedURL'></a>
### currentlySelectedURL `constants`

##### Summary

Stores the current message to enable re-sending if necessary

<a name='F-Joshf67-ServerConnector-Connector-imageDownloader'></a>
### imageDownloader `constants`

##### Summary

Stores the image result from an Image Downloader to be disposed of after a request

<a name='F-Joshf67-ServerConnector-Connector-imageDownloaderListener'></a>
### imageDownloaderListener `constants`

##### Summary

Used to listen to onSuccess/onError due to old Image downloader thread errors

<a name='F-Joshf67-ServerConnector-Connector-imageRequestTimeout'></a>
### imageRequestTimeout `constants`

##### Summary

Stores the current timeout (due to VRC) on the Image downloader

<a name='F-Joshf67-ServerConnector-Connector-messageBuffer'></a>
### messageBuffer `constants`

##### Summary

Holds all of the messages to send in DataList buffers

<a name='F-Joshf67-ServerConnector-Connector-messageTypeSize'></a>
### messageTypeSize `constants`

##### Summary

Controls how many bits are used for specifying the message type

<a name='F-Joshf67-ServerConnector-Connector-packingMessageBitSize'></a>
### packingMessageBitSize `constants`

##### Summary

Controls how many bits are packed into each message

<a name='F-Joshf67-ServerConnector-Connector-sendingImageMessage'></a>
### sendingImageMessage `constants`

##### Summary

Stores if the String Downloader is currently in use and awaiting a response

<a name='F-Joshf67-ServerConnector-Connector-sendingStringMessage'></a>
### sendingStringMessage `constants`

##### Summary

Stores if the String Downloader is currently in use and awaiting a response

<a name='F-Joshf67-ServerConnector-Connector-stringDownloaderListener'></a>
### stringDownloaderListener `constants`

##### Summary

Used to listen to onSuccess/onError of Stirng downloaders due to old Image downloader thread errors

<a name='F-Joshf67-ServerConnector-Connector-stringRequestTimeout'></a>
### stringRequestTimeout `constants`

##### Summary

Stores the current timeout (due to VRC) on the String downloader

<a name='M-Joshf67-ServerConnector-Connector-AddMessageToBuffer-System-Int32-'></a>
### AddMessageToBuffer(message) `method`

##### Summary

Adds a single message to the buffer to be sent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The message to add |

<a name='M-Joshf67-ServerConnector-Connector-AddMessagesToBuffer-VRC-SDK3-Data-DataList-'></a>
### AddMessagesToBuffer(messages) `method`

##### Summary

Adds multiple messages to the buffer to be sent (usually batched with a single response type on the first message)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| messages | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The messages to add |

<a name='M-Joshf67-ServerConnector-Connector-HandleMessage-System-String-'></a>
### HandleMessage(response) `method`

##### Summary

Required function for any children to implement to recieve messages

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The server XML response |

<a name='M-Joshf67-ServerConnector-Connector-IncrementMessage'></a>
### IncrementMessage() `method`

##### Summary

Increment the current message index and run any checks on the message buffer

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-ManagerStart'></a>
### ManagerStart() `method`

##### Summary

Virtual function for any children to add onto the Start function

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-ManagerUpdate'></a>
### ManagerUpdate() `method`

##### Summary

Virtual function for any children to add onto the Update function

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-ReadyToSendMessage'></a>
### ReadyToSendMessage() `method`

##### Summary

Make sure that everything is ready to send off a message before sending off a message

##### Returns

If the message is ready to be sent

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-SelectMessage'></a>
### SelectMessage() `method`

##### Summary

Select the next available message in the buffer if available

##### Returns

The message/url to send

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-SelectMessengerType'></a>
### SelectMessengerType() `method`

##### Summary

Select which type of downloader can be used for this part of the message.

StringDownloader will always be used on the first and last message to ensure the message was recieved
This will mean that messages may be delayed by up to 5 seconds on the first message if a previous message was sent within that time
A message that consists of two requests will not benefit from the Image Downloader optimization and may take up to, above delay + 5s, max 10s
Anything above two requests will have: (potential delay from above) + request sent out every 2.5s

##### Returns

The type of Downloader to use, True means String Downloader, False means Video Downloader

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-SendMessage'></a>
### SendMessage() `method`

##### Summary

Handle sending a message to a server if available

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-Start'></a>
### Start() `method`

##### Summary

Setup all the required downloader variables when initiated

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-Update'></a>
### Update() `method`

##### Summary

Update the String/Image downloader variables and set up next requests

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-UpdateImageDownloader'></a>
### UpdateImageDownloader() `method`

##### Summary

Check if the a response from the server has been returned and update the image downloader variable

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Connector-UpdateStringDownloader'></a>
### UpdateStringDownloader() `method`

##### Summary

Check if the a response from the server has been returned and update the string downloader variable

##### Parameters

This method has no parameters.

<a name='T-Joshf67-ServerConnector-ConnectorMessageType'></a>
## ConnectorMessageType `type`

##### Namespace

Joshf67.ServerConnector

##### Summary

Used so the server can understand what is supposed to happen for this response

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-AccountCreation'></a>
### AccountCreation `constants`

##### Summary

Any messages relating to account creation

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-AcknowledgeMessage'></a>
### AcknowledgeMessage `constants`

##### Summary

A message reserved for acknowledging that the user still exists

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-GeneralMessage'></a>
### GeneralMessage `constants`

##### Summary

Any general messages

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-Invalid'></a>
### Invalid `constants`

##### Summary

The default value, will fail to send

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-Login'></a>
### Login `constants`

##### Summary

Any messages relating to logging in

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-MessageFinished'></a>
### MessageFinished `constants`

##### Summary

A message reserved for any variable length data that can't be calculated

<a name='F-Joshf67-ServerConnector-ConnectorMessageType-ModifyItem'></a>
### ModifyItem `constants`

##### Summary

Any item related messages

<a name='T-Joshf67-ServerConnector-Downloader-ConnectorUrlTool'></a>
## ConnectorUrlTool `type`

##### Namespace

Joshf67.ServerConnector.Downloader

##### Summary

Used to store all of the URLs to connect to a server

<a name='F-Joshf67-ServerConnector-Downloader-ConnectorUrlTool-urls'></a>
### urls `constants`

##### Summary

Stores any of the URLs on this object

<a name='M-Joshf67-ServerConnector-Downloader-ConnectorUrlTool-ConvertMessageToVRCUrl-System-Int32-'></a>
### ConvertMessageToVRCUrl(input) `method`

##### Summary

Convert an input into the correct URL object

##### Returns

A VRC URL with the message encoded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The URL/message to send |

<a name='T-Joshf67-ServerConnector-Editors-ConnectorUrlToolEditor'></a>
## ConnectorUrlToolEditor `type`

##### Namespace

Joshf67.ServerConnector.Editors

##### Summary

Displays editor UI to help with creating the server connection URLs

<a name='M-Joshf67-ServerConnector-Editors-ConnectorUrlToolEditor-OnInspectorGUI'></a>
### OnInspectorGUI() `method`

##### Summary

Render the URL count for this URLTool

##### Parameters

This method has no parameters.

<a name='T-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager'></a>
## ConnectorUrlToolManager `type`

##### Namespace

Joshf67.ServerConnector.Downloader

##### Summary

Used to store all of the sub URL containers to enable better VRC world build speed

<a name='F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlCollections'></a>
### urlCollections `constants`

##### Summary

Contains every URL container assosiated with this manager

<a name='F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlCount'></a>
### urlCount `constants`

##### Summary

The total URLs currently stored/generated

<a name='F-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-urlPrefix'></a>
### urlPrefix `constants`

##### Summary

The starting URL prefix for messages

<a name='M-Joshf67-ServerConnector-Downloader-ConnectorUrlToolManager-ConvertMessageToVRCUrl-System-Int32-'></a>
### ConvertMessageToVRCUrl(input) `method`

##### Summary

Converts an int into the correct URL container index and requests the URL from it

##### Returns

A VRCUrl with the input message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The VRCUrl index to look for |

<a name='T-Joshf67-ServerConnector-Editors-ConnectorUrlToolManagerEditor'></a>
## ConnectorUrlToolManagerEditor `type`

##### Namespace

Joshf67.ServerConnector.Editors

##### Summary

Displays editor UI to help with creating the server connection URLs

<a name='M-Joshf67-ServerConnector-Editors-ConnectorUrlToolManagerEditor-OnInspectorGUI'></a>
### OnInspectorGUI() `method`

##### Summary

Render the main inputs and buttons to setup the URLTool

##### Parameters

This method has no parameters.

<a name='T-Joshf67-ServerConnector-Development-DevelopmentManager'></a>
## DevelopmentManager `type`

##### Namespace

Joshf67.ServerConnector.Development

##### Summary

Used to control the development modes of different classes all in one spot

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-ByteConverterMode'></a>
### ByteConverterMode `constants`

##### Summary

Stores the current development mode for the ByteConverter

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-ConnectorMode'></a>
### ConnectorMode `constants`

##### Summary

Stores the current development mode for the Connector

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-ImageListenerMode'></a>
### ImageListenerMode `constants`

##### Summary

Stores the current development mode for the ImageListener

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-MessagePackerMode'></a>
### MessagePackerMode `constants`

##### Summary

Stores the current development mode for the MessagePacker

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-SchemaMode'></a>
### SchemaMode `constants`

##### Summary

Stores the current development mode for the Schema

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-ServerResponseMode'></a>
### ServerResponseMode `constants`

##### Summary

Stores the current development mode for the ServerResponse

<a name='F-Joshf67-ServerConnector-Development-DevelopmentManager-StringListenerMode'></a>
### StringListenerMode `constants`

##### Summary

Stores the current development mode for the StringListener

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsByteConverterEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsByteConverterEnabled(mode) `method`

##### Summary

Tests if the development mode for Converter is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsConnectorEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsConnectorEnabled(mode) `method`

##### Summary

Tests if the development mode for Connector is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsEnabled-Joshf67-ServerConnector-Development-DevelopmentMode,Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsEnabled(requested,actual) `method`

##### Summary

Checks if the requested development mode is enabled for a specific class type.

##### Returns

True if the requested mode is enabled, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| requested | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The requested development mode. |
| actual | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The actual development mode for the class type. |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsImageListenerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsImageListenerEnabled(mode) `method`

##### Summary

Tests if the development mode for ImageListener is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsMessagePackerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsMessagePackerEnabled(mode) `method`

##### Summary

Tests if the development mode for MessagePacker is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsSchemaEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsSchemaEnabled(mode) `method`

##### Summary

Tests if the development mode for Schema is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsServerResponseEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsServerResponseEnabled(mode) `method`

##### Summary

Tests if the development mode for ServerResponse is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='M-Joshf67-ServerConnector-Development-DevelopmentManager-IsStringListenerEnabled-Joshf67-ServerConnector-Development-DevelopmentMode-'></a>
### IsStringListenerEnabled(mode) `method`

##### Summary

Tests if the development mode for StringListener is enabled

##### Returns

If the current mode is the same, or all is selected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mode | [Joshf67.ServerConnector.Development.DevelopmentMode](#T-Joshf67-ServerConnector-Development-DevelopmentMode 'Joshf67.ServerConnector.Development.DevelopmentMode') | The mode to test for |

<a name='T-Joshf67-ServerConnector-Development-DevelopmentMode'></a>
## DevelopmentMode `type`

##### Namespace

Joshf67.ServerConnector.Development

##### Summary

Used to control the depth of debugging

<a name='F-Joshf67-ServerConnector-Development-DevelopmentMode-Advanced'></a>
### Advanced `constants`

##### Summary

Indicates advanced development mode is enabled

<a name='F-Joshf67-ServerConnector-Development-DevelopmentMode-All'></a>
### All `constants`

##### Summary

Indicates all development modes are enabled

<a name='F-Joshf67-ServerConnector-Development-DevelopmentMode-Basic'></a>
### Basic `constants`

##### Summary

Indicates basic development mode is enabled

<a name='F-Joshf67-ServerConnector-Development-DevelopmentMode-None'></a>
### None `constants`

##### Summary

Indicates no development mode is enabled

<a name='F-Joshf67-ServerConnector-Development-DevelopmentMode-Warning'></a>
### Warning `constants`

##### Summary

Indicates that error development modes are enabled

<a name='T-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus'></a>
## DownloaderMessageStatus `type`

##### Namespace

Joshf67.ServerConnector.Downloader

##### Summary

Used to determine what response was recieved from

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Awaiting_Request'></a>
### Awaiting_Request `constants`

##### Summary

The downloader is awaiting a response from the server

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Failed_To_Send'></a>
### Failed_To_Send `constants`

##### Summary

The downloader failed to connect to the server

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Message_Sent'></a>
### Message_Sent `constants`

##### Summary

The downloader successfully sent a message

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Request_Error'></a>
### Request_Error `constants`

##### Summary

The server responded with an error

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Server_Error'></a>
### Server_Error `constants`

##### Summary

The downloader failed to connect to the server

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Type_Fail'></a>
### Type_Fail `constants`

##### Summary

The server responded with an invalid type response

<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-Unexpected_Request'></a>
### Unexpected_Request `constants`

##### Summary



<a name='F-Joshf67-ServerConnector-Downloader-DownloaderMessageStatus-User_Not_Logged_In'></a>
### User_Not_Logged_In `constants`

##### Summary

The server responded with a user not logged in response

<a name='T-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool'></a>
## GenerateConnectorUrlsTool `type`

##### Namespace

Joshf67.ServerConnector.Editors

##### Summary

Displays editor UI to help with creating the server connection URLs

<a name='M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-GenerateURLs-UnityEngine-GameObject,System-Int32,System-String-'></a>
### GenerateURLs(urlObject,urlsToGenerate,startingURL) `method`

##### Summary

Displays editor UI to help with creating the server connection URLs

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| urlObject | [UnityEngine.GameObject](#T-UnityEngine-GameObject 'UnityEngine.GameObject') | The object to add the URL children to |
| urlsToGenerate | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The amount of URLs to generate |
| startingURL | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The initial URL parameter to be prepended to the URL |

<a name='M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-HideWindow'></a>
### HideWindow() `method`

##### Summary

Close the editor window

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-OnGUI'></a>
### OnGUI() `method`

##### Summary

Displays editor UI to help with creating the server connection URLs

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Editors-GenerateConnectorUrlsTool-ShowWindow'></a>
### ShowWindow() `method`

##### Summary

Open the editor window

##### Parameters

This method has no parameters.

<a name='T-Joshf67-ServerConnector-Downloader-ImageDownloaderListener'></a>
## ImageDownloaderListener `type`

##### Namespace

Joshf67.ServerConnector.Downloader

##### Summary

This class was generated to solve an error with the Image Downloader where it can read erros from different threads
The solution was to extract the onsuccess/onerror to another script and report back to the main script

This is no longer needed however does split up the code for downloaders and connectors

<a name='F-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-DownloaderStatus'></a>
### DownloaderStatus `constants`

##### Summary

Stores if a message has recieved a response from a server

<a name='M-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-OnImageLoadError-VRC-SDK3-Image-IVRCImageDownload-'></a>
### OnImageLoadError(result) `method`

##### Summary

Image downloader is used purely to decrease response time, no result handling is needed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| result | [VRC.SDK3.Image.IVRCImageDownload](#T-VRC-SDK3-Image-IVRCImageDownload 'VRC.SDK3.Image.IVRCImageDownload') | The response from a server |

<a name='M-Joshf67-ServerConnector-Downloader-ImageDownloaderListener-OnImageLoadSuccess-VRC-SDK3-Image-IVRCImageDownload-'></a>
### OnImageLoadSuccess(result) `method`

##### Summary

Image downloader is used purely to decrease response time, no result handling is needed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| result | [VRC.SDK3.Image.IVRCImageDownload](#T-VRC-SDK3-Image-IVRCImageDownload 'VRC.SDK3.Image.IVRCImageDownload') | The response from a server |

<a name='T-Joshf67-ServerConnector-Packing-MessagePacker'></a>
## MessagePacker `type`

##### Namespace

Joshf67.ServerConnector.Packing

##### Summary

Static helper class that handles packing any messages together to compress the required bits of data

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-AddMessageBits-VRC-SDK3-Data-DataList@,System-Int32,System-Int32,System-Byte,System-Int32@,System-Int32@-'></a>
### AddMessageBits(packedChunks,bits,bitCount,chunkSize,currentChunk,chunkRemainingBits) `method`

##### Summary

Adds messages and parts of messages onto each other to compress the message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| packedChunks | [VRC.SDK3.Data.DataList@](#T-VRC-SDK3-Data-DataList@ 'VRC.SDK3.Data.DataList@') | The final DataList that all URLs are added to |
| bits | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The current bits being packed |
| bitCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The amount of bits being packed |
| chunkSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total size of every chunk |
| currentChunk | [System.Int32@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32@ 'System.Int32@') | The current chunk with messages packed into it |
| chunkRemainingBits | [System.Int32@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32@ 'System.Int32@') | The amount of bits left before this chunk is full |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataToken,VRC-SDK3-Data-DataList,System-Int32,System-Int32-'></a>
### CompressMessage(message,messageBytes,bitsToUse,packingType) `method`

##### Summary

Compress any built-in/unity types into a standard structure

Calling this function directly will alter the _messageBytes DataList to a compressed state

##### Returns

An DataDictionary containing 4 keys:
original_message == The original message,
bits_to_use == The bits required for the compress message,
message_bytes == The DataList of the bytes of the compressed message
packing_type == The PackingType of the compressed message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The message to compress |
| messageBytes | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The DataList Bytes for the message |
| bitsToUse | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The bits required from this message, will be calculated if not provided |
| packingType | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Determines the method used for packing bits |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataList,System-Int32,System-Int32-'></a>
### CompressMessage(message,bitsToUse,packingType) `method`

##### Summary

Compress any built-in/unity types into a standard structure

##### Returns

An DataDictionary containing 4 keys:
original_message == The original message,
bits_to_use == The bits required for the compress message,
message_bytes == The DataList of the bytes of the compressed message
packing_type == The PackingType of the compressed message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The message to compress |
| bitsToUse | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The bits required from this message, will be calculated if not provided |
| packingType | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Determines the method used for packing bits |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-System-Object,System-Int32,System-Int32-'></a>
### CompressMessage(message,bitsToUse,packingType) `method`

##### Summary

Compress any built-in/unity types into a standard structure

##### Returns

An DataDictionary containing 4 keys:
original_message == The original message,
bits_to_use == The bits required for the compress message,
message_bytes == The DataList of the bytes of the compressed message
packing_type == The PackingType of the compressed message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The message to compress |
| bitsToUse | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The bits required from this message, will be calculated if not provided |
| packingType | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Determines the method used for packing bits |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-CompressMessage-VRC-SDK3-Data-DataToken,System-Int32,System-Int32-'></a>
### CompressMessage(message,bitsToUse,packingType) `method`

##### Summary

Compress any DataToken types into a standard structure

##### Returns

An DataDictionary containing 4 keys:
original_message == The original message,
bits_to_use == The bits required for the compress message,
message_bytes == The DataList of the bytes of the compressed message
packing_type == The PackingType of the compressed message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The DataToken to compress |
| bitsToUse | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The bits required from this message, will be calculated if not provided |
| packingType | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Determines the method used for packing bits |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-IsCompressedMessage-System-Object,System-Boolean-'></a>
### IsCompressedMessage(message,logAsWarning) `method`

##### Summary

Compares if an object parameter is in the format of a compressed message

##### Returns

Boolean determining the structure type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The message to check |
| logAsWarning | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Determines if the message requires warning mode and will be logged as such |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-IsCompressedMessage-VRC-SDK3-Data-DataDictionary,System-Boolean-'></a>
### IsCompressedMessage(message,logAsWarning) `method`

##### Summary

Compares if a DataList parameter is in the format of a compressed message

##### Returns

Boolean determining the structure type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [VRC.SDK3.Data.DataDictionary](#T-VRC-SDK3-Data-DataDictionary 'VRC.SDK3.Data.DataDictionary') | The message to check |
| logAsWarning | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Determines if the message requires warning mode and will be logged as such |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-System-Object,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte-'></a>
### PackMessageBytesToURL(message,messageType,packedMessageBitSize,messageTypeSize) `method`

##### Summary

Tries to pack an object message into a useable url

##### Returns

A DataList containing all the packed/converted URLs

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to pack |
| messageType | [Joshf67.ServerConnector.ConnectorMessageType](#T-Joshf67-ServerConnector-ConnectorMessageType 'Joshf67.ServerConnector.ConnectorMessageType') | The type of message that is being sent |
| packedMessageBitSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total size of a packed chunk/message |
| messageTypeSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total bits count to be used for the message type |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-VRC-SDK3-Data-DataToken,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte-'></a>
### PackMessageBytesToURL(message,messageType,packedMessageBitSize,messageTypeSize) `method`

##### Summary

Pack a single DataToken message into a useable url

##### Returns

A DataList containing all the packed/converted URLs

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The DataToken to pack |
| messageType | [Joshf67.ServerConnector.ConnectorMessageType](#T-Joshf67-ServerConnector-ConnectorMessageType 'Joshf67.ServerConnector.ConnectorMessageType') | The type of message that is being sent |
| packedMessageBitSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total size of a packed chunk/message |
| messageTypeSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total bits count to be used for the message type |

<a name='M-Joshf67-ServerConnector-Packing-MessagePacker-PackMessageBytesToURL-VRC-SDK3-Data-DataList,Joshf67-ServerConnector-ConnectorMessageType,System-Byte,System-Byte-'></a>
### PackMessageBytesToURL(messages,messageType,packedMessageBitSize,messageTypeSize) `method`

##### Summary

Pack message bytes into a useable url

##### Returns

A DataList containing all the packed/converted URLs

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| messages | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The messages to pack |
| messageType | [Joshf67.ServerConnector.ConnectorMessageType](#T-Joshf67-ServerConnector-ConnectorMessageType 'Joshf67.ServerConnector.ConnectorMessageType') | The type of message that is being sent |
| packedMessageBitSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total size of a packed chunk/message |
| messageTypeSize | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The total bits count to be used for the message type |

<a name='T-Joshf67-ServerConnector-Packing-PackingType'></a>
## PackingType `type`

##### Namespace

Joshf67.ServerConnector.Packing

##### Summary

Used to determine what type of packing a DataStructure uses

<a name='F-Joshf67-ServerConnector-Packing-PackingType-BigEndian'></a>
### BigEndian `constants`

##### Summary

Indicates that the data uses Big Endian for its DataStructure

<a name='F-Joshf67-ServerConnector-Packing-PackingType-LittleEndian'></a>
### LittleEndian `constants`

##### Summary

Indicates that the data uses Little Endian for its DataStructure

<a name='F-Joshf67-ServerConnector-Packing-PackingType-None'></a>
### None `constants`

##### Summary

Used in functions where the PackingType should be inferred from the type

<a name='F-Joshf67-ServerConnector-Packing-PackingType-Sequential'></a>
### Sequential `constants`

##### Summary

Indicates that the Endian of this DataStructure,
doesn't matter and should be treated as sequential when packing

<a name='T-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit'></a>
## ServerConnectorTestSuit `type`

##### Namespace

Joshf67.ServerConnector.Development.Tests

##### Summary

A set of test functions to ensure underlying code is not broken

<a name='M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-CompareMessagePackerResults-System-String,VRC-SDK3-Data-DataList,VRC-SDK3-Data-DataList-'></a>
### CompareMessagePackerResults(testName,packedResults,expectedResults) `method`

##### Summary

Compare the results and expected results of a message packing

##### Returns

Boolean if any test fails

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| testName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the test |
| packedResults | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The packed results |
| expectedResults | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The expected results |

<a name='M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-LogTestFail-System-String,VRC-SDK3-Data-DataList-'></a>
### LogTestFail(testName,errors) `method`

##### Summary

Log any test that failed to the console

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| testName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The test that failed |
| errors | [VRC.SDK3.Data.DataList](#T-VRC-SDK3-Data-DataList 'VRC.SDK3.Data.DataList') | The errors with the test |

<a name='M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-RunTests'></a>
### RunTests() `method`

##### Summary

Runs all of the tests

##### Returns

Returns if any of the test failed

##### Parameters

This method has no parameters.

<a name='M-Joshf67-ServerConnector-Development-Tests-ServerConnectorTestSuit-TestMessagePacker'></a>
### TestMessagePacker() `method`

##### Summary

Run tests on the message packer

##### Returns

If any of the tests failed

##### Parameters

This method has no parameters.

<a name='T-Joshf67-ServerConnector-Server-ServerResponse'></a>
## ServerResponse `type`

##### Namespace

Joshf67.ServerConnector.Server

##### Summary

Base abstract class to allow generic server response reading

<a name='F-Joshf67-ServerConnector-Server-ServerResponse-_content'></a>
### _content `constants`

##### Summary

Stores the parsed content of the response message into an easily accessible place

<a name='F-Joshf67-ServerConnector-Server-ServerResponse-_response'></a>
### _response `constants`

##### Summary

Stores the full message recieved from a server into an easily accessible place

<a name='F-Joshf67-ServerConnector-Server-ServerResponse-_type'></a>
### _type `constants`

##### Summary

Store the parsed type of this response into an easily accessible place to not have to cast in the future

<a name='P-Joshf67-ServerConnector-Server-ServerResponse-Content'></a>
### Content `property`

##### Summary

Public getter for the content of the response

<a name='P-Joshf67-ServerConnector-Server-ServerResponse-Response'></a>
### Response `property`

##### Summary

Public getter for the full message recieved from a server

<a name='P-Joshf67-ServerConnector-Server-ServerResponse-Type'></a>
### Type `property`

##### Summary

Public getter for the type of response

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageContent-System-String-'></a>
### GetMessageContent(response) `method`

##### Summary

Parses a JSON String and finds the Response content

##### Returns

The content of a response or an error if invalid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageContent-VRC-SDK3-Data-DataDictionary-'></a>
### GetMessageContent(response) `method`

##### Summary

Parses a JSON DataDictionary and finds the Response content

##### Returns

The content of a response or an error if invalid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [VRC.SDK3.Data.DataDictionary](#T-VRC-SDK3-Data-DataDictionary 'VRC.SDK3.Data.DataDictionary') | The JSON DataDictionary to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageType-System-String-'></a>
### GetMessageType(response) `method`

##### Summary

Parses a JSON String and finds the Response type

##### Returns

The response type of the message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-GetMessageType-VRC-SDK3-Data-DataDictionary-'></a>
### GetMessageType(response) `method`

##### Summary

Parses a JSON DataDictionary and finds the Response type

##### Returns

The response type of the message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [VRC.SDK3.Data.DataDictionary](#T-VRC-SDK3-Data-DataDictionary 'VRC.SDK3.Data.DataDictionary') | The JSON DataDictionary to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-HandleResponse-VRC-SDK3-Data-DataDictionary,VRC-SDK3-Data-DataToken@-'></a>
### HandleResponse(response,HandleResult) `method`

##### Summary

Handles the parsed message

##### Returns

Boolean if the response was parsed properly

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [VRC.SDK3.Data.DataDictionary](#T-VRC-SDK3-Data-DataDictionary 'VRC.SDK3.Data.DataDictionary') | The JSON DataDictionary to be handled |
| HandleResult | [VRC.SDK3.Data.DataToken@](#T-VRC-SDK3-Data-DataToken@ 'VRC.SDK3.Data.DataToken@') | The result of the ServerRespons handler |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-LogServerResponse-VRC-SDK3-Data-DataToken-'></a>
### LogServerResponse(response) `method`

##### Summary

Logs a server response and all of it's variables

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | [VRC.SDK3.Data.DataToken](#T-VRC-SDK3-Data-DataToken 'VRC.SDK3.Data.DataToken') | The response to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-LogServerResponse-System-Int32,VRC-SDK3-Data-DataList@-'></a>
### LogServerResponse(indentLevel,recusrionStack) `method`

##### Summary

Recursively logs a server response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indentLevel | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The current level of recursion in the parse |
| recusrionStack | [VRC.SDK3.Data.DataList@](#T-VRC-SDK3-Data-DataList@ 'VRC.SDK3.Data.DataList@') | Recursion causes issues with variables, so implement own stack |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-Parse-System-String,VRC-SDK3-Data-DataToken@-'></a>
### Parse(message,HandleResult) `method`

##### Summary

Parses a JSON String and handle the message

##### Returns

Boolean if the response was handled or not

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |
| HandleResult | [VRC.SDK3.Data.DataToken@](#T-VRC-SDK3-Data-DataToken@ 'VRC.SDK3.Data.DataToken@') | The result of the ServerRespons handler |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-ParseInitialResponse-System-String,VRC-SDK3-Data-DataDictionary@-'></a>
### ParseInitialResponse(message,response) `method`

##### Summary

Parses a JSON string into the JSON DataDictionary equivilent

##### Returns

If the message was parsed correctly

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |
| response | [VRC.SDK3.Data.DataDictionary@](#T-VRC-SDK3-Data-DataDictionary@ 'VRC.SDK3.Data.DataDictionary@') | The resulting JSON DataDictionary |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-ParseWithoutHandling-System-String-'></a>
### ParseWithoutHandling(message) `method`

##### Summary

Parses a JSON String and does not try to handle it, useful for saving logic for later

##### Returns

Boolean if the response was handled or not

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |

<a name='M-Joshf67-ServerConnector-Server-ServerResponse-ParseWithoutResult-System-String-'></a>
### ParseWithoutResult(message) `method`

##### Summary

Parses a JSON String and handle the response but ignore the result

##### Returns

Boolean if the response was handled or not

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The JSON String to parse |

<a name='T-Joshf67-ServerConnector-Server-ServerResponseType'></a>
## ServerResponseType `type`

##### Namespace

Joshf67.ServerConnector.Server

##### Summary

Used to determine the response type from a server

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Account_Creation_Complete'></a>
### Account_Creation_Complete `constants`

##### Summary

The server was able to create a user for the built login hash

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Added_Item'></a>
### Added_Item `constants`

##### Summary

The server has updated a user's inventory items to add the new items

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Failed'></a>
### Failed `constants`

##### Summary

The server failed to recieve and handle the message for some reason

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Failed_To_Parse'></a>
### Failed_To_Parse `constants`

##### Summary

The server was unable to parse the message

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Item_Updated'></a>
### Item_Updated `constants`

##### Summary

The server has recieved an update to the item related message

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Complete'></a>
### Login_Complete `constants`

##### Summary

The server managed to find a user for the built login hash

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Failed'></a>
### Login_Failed `constants`

##### Summary

The server failed to find a user for the built login hash

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Login_Updated'></a>
### Login_Updated `constants`

##### Summary

The login hash was updated

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-None'></a>
### None `constants`

##### Summary

The server did not respond with a type

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Removed_Item'></a>
### Removed_Item `constants`

##### Summary

The server has updated a user's inventory items to remove the requested items

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Server_Error'></a>
### Server_Error `constants`

##### Summary

The server encountered an error with the request

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Succeeded'></a>
### Succeeded `constants`

##### Summary

The server succeeded in recieving and handling the message

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Type_Fail'></a>
### Type_Fail `constants`

##### Summary

The server was expecting a message with a different type

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-Unexpected_Request'></a>
### Unexpected_Request `constants`

##### Summary

The server was not expecting a response

<a name='F-Joshf67-ServerConnector-Server-ServerResponseType-User_Not_Logged_In'></a>
### User_Not_Logged_In `constants`

##### Summary

The user is not currently logged in when making a request

<a name='T-Joshf67-ServerConnector-Downloader-StringDownloaderListener'></a>
## StringDownloaderListener `type`

##### Namespace

Joshf67.ServerConnector.Downloader

##### Summary

This class was generated because of an issue with the Image Downloader where it can read erros from different threads,
The solution was to extract the onsuccess/onerror to another script and report back to the main script.

This is no longer needed however does split up the code for downloaders and connectors

<a name='F-Joshf67-ServerConnector-Downloader-StringDownloaderListener-DownloaderStatus'></a>
### DownloaderStatus `constants`

##### Summary

Stores if a message has recieved a response from a server

<a name='F-Joshf67-ServerConnector-Downloader-StringDownloaderListener-requestResult'></a>
### requestResult `constants`

##### Summary

Stores the last recieved response from a server incase an error occurs

<a name='P-Joshf67-ServerConnector-Downloader-StringDownloaderListener-RequestResult'></a>
### RequestResult `property`

##### Summary

Public getter for the last recieved response

<a name='M-Joshf67-ServerConnector-Downloader-StringDownloaderListener-OnStringLoadError-VRC-SDK3-StringLoading-IVRCStringDownload-'></a>
### OnStringLoadError(result) `method`

##### Summary

Handle String Downloader error message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| result | [VRC.SDK3.StringLoading.IVRCStringDownload](#T-VRC-SDK3-StringLoading-IVRCStringDownload 'VRC.SDK3.StringLoading.IVRCStringDownload') | The response from the server |

<a name='M-Joshf67-ServerConnector-Downloader-StringDownloaderListener-OnStringLoadSuccess-VRC-SDK3-StringLoading-IVRCStringDownload-'></a>
### OnStringLoadSuccess(result) `method`

##### Summary

Handle String Downloader successful message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| result | [VRC.SDK3.StringLoading.IVRCStringDownload](#T-VRC-SDK3-StringLoading-IVRCStringDownload 'VRC.SDK3.StringLoading.IVRCStringDownload') | The response from the server |
