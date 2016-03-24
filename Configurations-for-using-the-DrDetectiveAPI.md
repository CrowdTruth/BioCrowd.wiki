Before you can use the API that connects BioCrowd to CrowdTruth, BioCrowd needs to be configured so that it knows where the API of CrowdTruth is located. 

In your biocrowd installation, edit *app/config/webhook.php*.

return array(

    'URL' => 'http://<your-crowdtruth-url>/game/detective/',

);

Set the URL to the location where your CrowdTruth instance is installed, for example *http://crowdtruth/game/detective/*.

All done! 