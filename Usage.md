Altar can be used with simply sending a message to a specific queue

Message object is very simple, additional fields will be added.

##Example Altar Message

	{
		"source_bucket": "ino-altar", 
		"source_path": "originals/IMG_3638.jpg",
		"overwrite": "True",
		"backup": "True"
		"target_quality": "60"
	}

## Message Fields
### source_bucket
S3 bucket of source file

### source_path
S3 path of source file without bucket

### overwrite
If overwrite parameter set True, Altar will replace original file with optimized version. It's recommended to set Backup True when overwrite is active.
Default: False

### backup
If set true, Altar will copy original file to destination path**/backup/**
Default: True

### target_quality 
Target quality setting for jpeg lossy compression.
Range: 1-100 
Default: 80

### header
Http headers for target file. Source file's http headers will be kept if this parameter is not set by user
Default: Original file's headers