Uri uri = Uri.dataFromString(“HTML文本”, mimeType:'text/html', encoding: Encoding.getByName('utf-8'));

_controller.loadUrl(uri.toString());
