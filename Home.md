Welcome to the temp wiki!

message AnaConfigV2 {
    optional string modelKey = 1;
    optional string name = 2;
    optional ReferenceDO statRef = 3;
    optional AnalyticsScopeType scopeType = 4;
    repeated string scopeFilterClauses = 5; //query for the metric entities.
    repeated string aggLevel = 6; //aggregate over vm, application, configuration, none or others. Keep it a string to expose flexibility.
    repeated MetricName metrics = 7;
    repeated com.vnera.common.KeyValueDO properties = 8;
    optional bool enabled = 9 [default = true];
    repeated string subsMk = 10;
    optional BasicInfo info = 11;
    repeated string scopeMk = 12;
    optional string eventSeverity = 13;
    optional AnaConfigTemplateInfo templateInfo = 14;
    repeated string __searchTags = 15 [(ignoreChange) = true];
    repeated MetricAggregation aggregation = 16;
    repeated string relatedEntities = 18;
    optional AnalyticsConfigType configType = 20;
    optional AnaConditionTree conditionTree = 21;
    optional int32 metricEntityOt = 22;
}

message AnaConditionTree {
    repeated AnaConditionNode node = 1;
    optional int32 rootConditionNodeId = 2;
}

message BucketConfig {
    optional string modelKey = 1;
    optional string bucketMk = 2;
    repeated int64 metricEntityOids = 3;
    optional string parentMk = 4;
    repeated AnaAlgoProperties algoProperties = 5;
    repeated string relatedEntities = 7;
    optional string entityMk = 8; // bucket entity
}

message MetricAggregation {
    optional AnalyticsAggType aggType = 1;
    optional MetricName metricNames = 2;
    optional MetricName derivedMetricName = 3;
}

message AnaConditionNode {
    enum AnaConditionNodeType {
        OR = 1;
        AND = 2;
        NOT = 3;
        LEAF = 4;
    }
    optional int32 id = 1; // common
    optional AnaConditionNodeType nodeType = 2;// can be OR, AND, NOT, LEAF
    repeated int32 childId = 3; // only applicable for Non Base Condition
    optional **AnaAlgoProperties** algoProperties = 4;
    optional AnalyticsThresholdAlgo algoType = 5;// is an Enum {static, dynamic}, only  applicable for Base Condition
}

message AnaAlgoProperties {
    optional MetricName derivedMetric = 1;// only applicable for Base Condition
    repeated com.vnera.common.KeyValueDO properties = 2;// only applicable for Base Condition
}