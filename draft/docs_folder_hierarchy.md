# Docs Folder Hierarchy

Complete folder structure of the `docs` directory with all subdirectories.

Generated: $(Get-Date -Format "yyyy-MM-dd HH:mm:ss")

## Folder Structure

```
docs/
├── 00_Project_Overview/
│   ├── 00_01_Level1_Architecture_Overview.md
│   ├── 00_Project_Overview.md
│   ├── BrainStorm.md
│   └── ProjectSubWorks_Draft001.md
│
├── 01_PCClient/
│   ├── 01_01_PCC_PCAgentCore/
│   │   ├── 01_01_01_PCC_PCA_ServiceCore/
│   │   ├── 01_01_02_PCC_PCA_SyncEngine/
│   │   ├── 01_01_03_PCC_PCA_ProcessControl/
│   │   ├── 01_01_04_PCC_PCA_UILayer/
│   │   ├── 01_01_05_PCC_PCA_ChildInteraction/
│   │   ├── 01_01_06_PCC_PCA_LocalStorage/
│   │   ├── 01_01_07_PCC_PCA_AntiTamper/
│   │   ├── 01_01_08_PCC_PCA_Logging/
│   │   └── 01_01_09_PCC_PCA_SecureCommunication/
│   ├── 01_02_PCC_ActivityDetectionContext/
│   │   ├── 01_02_01_PCC_ADAC_DomainAppClassification/
│   │   ├── 01_02_02_PCC_ADAC_InteractionScoring/
│   │   ├── 01_02_03_PCC_ADAC_FalsePositiveFiltering/
│   │   └── 01_02_04_PCC_ADAC_ContextProfiles/
│   ├── 01_03_PCC_TaskRewardClientUI/
│   │   ├── 01_03_01_PCC_TARCUI_TaskListFiltersProgress/
│   │   ├── 01_03_02_PCC_TARCUI_TaskCompletionFlow/
│   │   └── 01_03_03_PCC_TARCUI_RewardShowcase/
│   ├── 01_04_PCC_EngagementGamification/
│   │   ├── 01_04_01_PCC_EAG_BadgeLevelStreakRules/
│   │   ├── 01_04_02_PCC_EAG_CelebrationNotifications/
│   │   └── 01_04_03_PCC_EAG_NudgeReminders/
│   ├── 01_05_PCC_EnforcementControls/
│   │   ├── 01_05_01_PCC_EAC_AppProcessBlocking/
│   │   ├── 01_05_02_PCC_EAC_TemporaryOverrides/
│   │   └── 01_05_03_PCC_EAC_BreakTimers/
│   ├── 01_06_PCC_SyncOfflineQueue/
│   │   ├── 01_06_01_PCC_SAOQ_EventQueue/
│   │   ├── 01_06_02_PCC_SAOQ_DeltaCompression/
│   │   └── 01_06_03_PCC_SAOQ_ConflictResolution/
│   ├── 01_07_PCC_AntiTamperIntegrity/
│   │   ├── 01_07_01_PCC_ATI_ServiceProtection/
│   │   ├── 01_07_02_PCC_ATI_IntegrityVerification/
│   │   └── 01_07_03_PCC_ATI_AnomalyDetection/
│   ├── 01_08_PCC_LocalStorageCaching/
│   │   ├── 01_08_01_PCC_LSAC_EncryptedStorage/
│   │   ├── 01_08_02_PCC_LSAC_CacheManagement/
│   │   └── 01_08_03_PCC_LSAC_DataMinimization/
│   └── 01_09_PCC_TelemetryCrashCollection/
│       ├── 01_09_01_PCC_TACC_EventSchemaMetrics/
│       ├── 01_09_02_PCC_TACC_CrashCollector/
│       └── 01_09_03_PCC_TACC_SamplingPII/
│
├── 02_MobileParentApp/
│   ├── 02_01_MPA_OnboardingTemplates/
│   │   ├── 02_01_01_MPA_OAT_AgeBasedTemplates/
│   │   ├── 02_01_02_MPA_OAT_ProfileQuestionnaire/
│   │   └── 02_01_03_MPA_OAT_DevicePairingGuide/
│   ├── 02_02_MPA_TaskRuleManagement/
│   │   ├── 02_02_01_MPA_TARM_TaskRuleCreation/
│   │   ├── 02_02_02_MPA_TARM_ProfileModes/
│   │   └── 02_02_03_MPA_TARM_BulkEditing/
│   ├── 02_03_MPA_LiveMonitoringSummaries/
│   │   ├── 02_03_01_MPA_LMAS_RealTimeStatus/
│   │   ├── 02_03_02_MPA_LMAS_SummaryReports/
│   │   └── 02_03_03_MPA_LMAS_UsageBreakdown/
│   ├── 02_04_MPA_NotificationsApprovals/
│   │   ├── 02_04_01_MPA_NAA_PushNotifications/
│   │   ├── 02_04_02_MPA_NAA_ApprovalFlows/
│   │   └── 02_04_03_MPA_NAA_QuickResponse/
│   ├── 02_05_MPA_RewardsStore/
│   │   ├── 02_05_01_MPA_RAS_RewardCatalog/
│   │   ├── 02_05_02_MPA_RAS_RequestApprovalCycle/
│   │   └── 02_05_03_MPA_RAS_DeliveryConstraints/
│   └── 02_06_MPA_AccessibilityLocalization/
│       ├── 02_06_01_MPA_AAL_LocalizationUI/
│       ├── 02_06_02_MPA_AAL_AccessibilityShortcuts/
│       └── 02_06_03_MPA_AAL_RegionalSettings/
│
├── 03_BackendAPICloudServices/
│   ├── 03_01_BApiCS_APIGatewayAuthZ/
│   │   ├── 03_01_01_BApiCS_AGAAZ_JWTOAuthRBAC/
│   │   ├── 03_01_02_BApiCS_AGAAZ_RateLimitThrottling/
│   │   └── 03_01_03_BApiCS_AGAAZ_VersioningSchema/
│   ├── 03_02_BApiCS_TaskService/
│   │   ├── 03_02_01_BApiCS_TS_TaskCRUD/
│   │   ├── 03_02_02_BApiCS_TS_EvidenceReviewFlow/
│   │   └── 03_02_03_BApiCS_TS_IndexingCache/
│   ├── 03_03_BApiCS_RuleEngineService/
│   │   ├── 03_03_01_BApiCS_RES_RuleManagement/
│   │   ├── 03_03_02_BApiCS_RES_PolicyEvaluationAPI/
│   │   └── 03_03_03_BApiCS_RES_PolicyVersioning/
│   ├── 03_04_BApiCS_ActivityInferenceService/
│   │   ├── 03_04_01_BApiCS_AIS_ContextClassification/
│   │   ├── 03_04_02_BApiCS_AIS_InteractionScoring/
│   │   └── 03_04_03_BApiCS_AIS_ModelUpdates/
│   ├── 03_05_BApiCS_RewardsGamificationService/
│   │   ├── 03_05_01_BApiCS_RAGS_RewardRules/
│   │   ├── 03_05_02_BApiCS_RAGS_DeliveryExpiry/
│   │   └── 03_05_03_BApiCS_RAGS_EventTriggers/
│   ├── 03_06_BApiCS_UserDeviceManagement/
│   │   ├── 03_06_01_BApiCS_UDM_FamilyStructure/
│   │   ├── 03_06_02_BApiCS_UDM_DevicePairing/
│   │   └── 03_06_03_BApiCS_UDM_MultiDeviceSync/
│   ├── 03_07_BApiCS_LoggingAudit/
│   │   ├── 03_07_01_BApiCS_LAA_StructuredLogging/
│   │   ├── 03_07_02_BApiCS_LAA_AuditTrail/
│   │   └── 03_07_03_BApiCS_LAA_SearchExport/
│   ├── 03_08_BApiCS_TelemetryMetrics/
│   │   ├── 03_08_01_BApiCS_TAM_PerformanceMetrics/
│   │   ├── 03_08_02_BApiCS_TAM_HealthChecks/
│   │   └── 03_08_03_BApiCS_TAM_MonitoringDashboard/
│   └── 03_09_BApiCS_StorageBackup/
│       ├── 03_09_01_BApiCS_SAB_BackupVersioning/
│       ├── 03_09_02_BApiCS_SAB_EncryptionKeyManagement/
│       └── 03_09_03_BApiCS_SAB_DataMinimizationRegional/
│
├── 04_TaskScheduleEngine/
│   ├── 04_01_TSE_TaskModeling/
│   │   ├── 04_01_01_TSE_TM_TaskTypesTemplates/
│   │   ├── 04_01_02_TSE_TM_TaskGroupsDependencies/
│   │   └── 04_01_03_TSE_TM_GoalPointStreak/
│   ├── 04_02_TSE_Scheduling/
│   │   ├── 04_02_01_TSE_S_DailyWeeklyPlan/
│   │   ├── 04_02_02_TSE_S_HolidaySchoolMode/
│   │   └── 04_02_03_TSE_S_ReschedulingRules/
│   ├── 04_03_TSE_CompletionEvidence/
│   │   ├── 04_03_01_TSE_CAE_AutomaticSignals/
│   │   ├── 04_03_02_TSE_CAE_ManualApproval/
│   │   └── 04_03_03_TSE_CAE_PartialCompletion/
│   ├── 04_04_TSE_ConflictPriorityHandling/
│   │   ├── 04_04_01_TSE_CAPH_ConflictDetection/
│   │   ├── 04_04_02_TSE_CAPH_PreemptionPolicies/
│   │   └── 04_04_03_TSE_CAPH_UserSuggestions/
│   └── 04_05_TSE_RewardsHook/
│       ├── 04_05_01_TSE_RH_CompletionRewardTrigger/
│       ├── 04_05_02_TSE_RH_StreakUpdate/
│       └── 04_05_03_TSE_RH_ThresholdControl/
│
├── 05_RulePolicyEngine/
│   ├── 05_01_RPE_TimeUsageRules/
│   │   ├── 05_01_01_RPE_TUR_TimeSlotRules/
│   │   ├── 05_01_02_RPE_TUR_GameAppLimits/
│   │   └── 05_01_03_RPE_TUR_TimezoneDST/
│   ├── 05_02_RPE_ContentSiteAppRules/
│   │   ├── 05_02_01_RPE_CASAR_DomainAppPolicies/
│   │   ├── 05_02_02_RPE_CASAR_EducationSitePriority/
│   │   └── 05_02_03_RPE_CASAR_RealTimeRuleUpdate/
│   ├── 05_03_RPE_ConditionEvaluation/
│   │   ├── 05_03_01_RPE_CE_ConditionCalculation/
│   │   ├── 05_03_02_RPE_CE_ThresholdConfidence/
│   │   └── 05_03_03_RPE_CE_MultiSignalFusion/
│   ├── 05_04_RPE_ExceptionsOverrides/
│   │   ├── 05_04_01_RPE_EAO_TemporaryOverrides/
│   │   ├── 05_04_02_RPE_EAO_ProfileDateRanges/
│   │   └── 05_04_03_RPE_EAO_LoggingRollback/
│   └── 05_05_RPE_CompliancePrivacyGuardrails/
│       ├── 05_05_01_RPE_CAPG_DataMinimizationAge/
│       ├── 05_05_02_RPE_CAPG_PIIProtection/
│       └── 05_05_03_RPE_CAPG_PolicyVersioningAudit/
│
├── 06_Identity,FamilyDeviceManagement/
│   ├── 06_01_IFDM_Authentication/
│   │   ├── 06_01_01_IFDM_A_MFAOptions/
│   │   ├── 06_01_02_IFDM_A_DeviceBindingAuth/
│   │   └── 06_01_03_IFDM_A_SessionPolicies/
│   ├── 06_02_IFDM_RolesPermissions/
│   │   ├── 06_02_01_IFDM_RAP_RoleMatrix/
│   │   ├── 06_02_02_IFDM_RAP_DelegationLimitedMode/
│   │   └── 06_02_03_IFDM_RAP_PermissionVersioning/
│   ├── 06_03_IFDM_DevicePairingTrust/
│   │   ├── 06_03_01_IFDM_DPAT_AgentAccountPairing/
│   │   ├── 06_03_02_IFDM_DPAT_DeviceTrustScore/
│   │   └── 06_03_03_IFDM_DPAT_LostStolenHandling/
│   └── 06_04_IFDM_DataPrivacyControls/
│       ├── 06_04_01_IFDM_DPC_ConsentManagement/
│       ├── 06_04_02_IFDM_DPC_DeletionAnonymization/
│       └── 06_04_03_IFDM_DPC_RegionalPreferences/
│
├── 07_NotificationSystem/
│   ├── 07_01_NS_PushReal-time/
│   │   ├── 07_01_01_NS_PRT_MobilePushPCAlerts/
│   │   ├── 07_01_02_NS_PRT_QuietHoursRetry/
│   │   └── 07_01_03_NS_PRT_DeliveryFeedback/
│   ├── 07_02_NS_EventRoutingTemplates/
│   │   ├── 07_02_01_NS_ERAT_MultilingualTemplates/
│   │   ├── 07_02_02_NS_ERAT_EventChannelMapping/
│   │   └── 07_02_03_NS_ERAT_RateLimitPriority/
│   ├── 07_03_NS_ApprovalFlows/
│   │   ├── 07_03_01_NS_AF_ApprovalChain/
│   │   ├── 07_03_02_NS_AF_DualParentApproval/
│   │   └── 07_03_03_NS_AF_SLAReminders/
│   └── 07_04_NS_DigestSummaries/
│       ├── 07_04_01_NS_DAS_DailyWeeklyDigest/
│       ├── 07_04_02_NS_DAS_CustomizableContent/
│       └── 07_04_03_NS_DAS_SchedulingABTesting/
│
├── 08_SecurityAnti-TamperSystem/
│   ├── 08_01_SAT_AntiTamper/
│   │   ├── 08_01_01_SAT_AT_ServiceKillPrevention/
│   │   ├── 08_01_02_SAT_AT_DebuggerVMDetection/
│   │   └── 08_01_03_SAT_AT_TamperReporting/
│   ├── 08_02_SAT_IntegrityPinning/
│   │   ├── 08_02_01_SAT_IAP_CertificatePinning/
│   │   ├── 08_02_02_SAT_IAP_SignatureVerification/
│   │   └── 08_02_03_SAT_IAP_ConfigValidation/
│   ├── 08_03_SAT_AnomalyDetection/
│   │   ├── 08_03_01_SAT_AD_AgentBehaviorAnomalies/
│   │   ├── 08_03_02_SAT_AD_ThresholdPolicies/
│   │   └── 08_03_03_SAT_AD_CorrelationAnalysis/
│   └── 08_04_SAT_DataProtection/
│       ├── 08_04_01_SAT_DP_EndToEndEncryption/
│       ├── 08_04_02_SAT_DP_SensitiveDataMasking/
│       └── 08_04_03_SAT_DP_PrivacyPolicyEnforcement/
│
└── 09_AdminPanel/
    ├── 09_01_AP_UserFamilyAdmin/
    │   ├── 09_01_01_AP_UAFA_AccountRoleManagement/
    │   ├── 09_01_02_AP_UAFA_FamilyStructureEditing/
    │   └── 09_01_03_AP_UAFA_RestrictedReadOnlyUsers/
    ├── 09_02_AP_LogsAuditReview/
    │   ├── 09_02_01_AP_LAAR_SecureLogSearch/
    │   ├── 09_02_02_AP_LAAR_AuditTrailReview/
    │   └── 09_02_03_AP_LAAR_RetentionPolicySettings/
    ├── 09_03_AP_SystemMonitoring/
    │   ├── 09_03_01_AP_SM_MetricsDashboard/
    │   ├── 09_03_02_AP_SM_HealthChecksQueue/
    │   └── 09_03_03_AP_SM_CapacityErrorTrends/
    └── 09_04_AP_ContentPolicyCatalog/
        ├── 09_04_01_AP_CAPC_RuleTemplatePackages/
        ├── 09_04_02_AP_CAPC_PublishingRollback/
        └── 09_04_03_AP_CAPC_LocalizedContentManagement/
```

## Summary

- **Level 1 Folders:** 9 (01-09, excluding 00_Project_Overview)
- **Level 2 Folders:** 48
- **Level 3 Folders:** 144
- **Total Folders:** 201 (including root `docs` folder)

## Naming Convention

- **Level 1:** `XX_Level1Name` (e.g., `01_PCClient`)
- **Level 2:** `XX_YY_Level1Abbr_Level2Name` (e.g., `01_01_PCC_PCAgentCore`)
- **Level 3:** `XX_YY_ZZ_Level1Abbr_Level2Abbr_Level3Name` (e.g., `01_01_01_PCC_PCA_ServiceCore`)

