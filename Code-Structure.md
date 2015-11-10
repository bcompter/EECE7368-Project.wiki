#sequential.c
Main entry point for the application

## Functions
* int main()
* calc_motion_vector(KLT_FeatureTable ft, int nFrame)

### Functions Called
* KLTCreateTrackingContext
* KLTPrintTrackingContext
* KLTCreateFeatureList
* KLTCreateFeatureTable
* pgmReadFile
* KLTSelectGoodFeatures
* KLTTrackFeatures
* KLTReplaceLostFeatures
* KLTStoreFeatureList
* calc_motion_vector
* KLTWriteFeatureTable
* KLTFreeFeatureTable
* KLTFreeFeatureList
* KLTFreeTrackingContext
* cvCreateImage
* cvSaveImage
* cvReleaseImage
