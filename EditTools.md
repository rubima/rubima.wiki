るびま編集に有益なスクリプトを記しています。

## 注意

[各号表紙から目次を作るスクリプト](#create_toc)内の`id`と`pass`や[ファイルをアップロードするスクリプト](#file_upload)内の`ID`と`PASSWORD`の値は適切なものに置換してください。

## 編集指針チェック

るびまのGitHubリポジトリにある[tools/rubima-lint.rb](https://github.com/rubima/rubima/blob/master/tools/rubima-lint.rb)を使用してください。

## <a name="create_toc">各号表紙から目次を作るスクリプト
```ruby
require 'open-uri'
require 'base64'
require 'kconv'

id   = 'NEED_CHANGE'
pass = 'NEED_CHANGE'
uri  = 'http://wiki.fdiary.net/.RubiMa/?c=edit;p=0010'

auth = Base64.encode64("#{id}:#{pass}").strip

data = nil
open(uri, 'Authorization' => "Basic #{auth}=="){|f|
  data = f.read.tosjis
}

def remove_title str
  if /(.+)\|(.+)/ =~ str
    "[[#{$2}"
  else
    str
  end
end

data.each{|line|
  if /\A!!.+(\[\[.+\]\])/ =~ line
    puts '* ' + remove_title($1)
  end
}
```

## <a name="file_upload">ファイルをアップロードするスクリプト

```ruby
#
# ruby upload.rb [page_name] [files...]
#

UploadURL = 'http://wiki.fdiary.net/.RubiMa/attach.cgi'
ID        = 'NEED_CHANGE'
PASSWORD  = 'NEED_CHANGE'

###

require 'net/http'
require 'uri'
require 'base64'
require 'kconv'

Net::HTTP.version_1_2

class MultiPart
  def initialize
    @boundary = '----' + Time.now.to_i.to_s(36) + '--' + rand(10000).to_s(36)
    @data = []
  end

  attr_reader :boundary

  def add_part name, data, content_type=nil, misc = ''
    @data << "--#{@boundary}"
    @data << %Q(content-disposition: form-data; name="#{name}"#{misc})
    @data << "content-type: #{content_type}" if content_type
    @data << ''
    @data << data
    @data << "--#{@boundary}"
  end

  def add_file name, file
    add_part name, open(file, 'rb'){|f| f.read},
             'application/octet-stream', "; filename=\"#{file}\""
  end

  def to_str
    @data.join("\r\n") + "--\r\n"
  end
end

def upload page_name, files
  uri  = URI.parse(UploadURL)
  auth = Base64.encode64("#{ID}:#{PASSWORD}").strip

  files.each{|file|
    p file
    mp = MultiPart.new
    mp.add_part 'p', page_name
    mp.add_part 'command', 'edit'
    mp.add_file 'attach_file', file
    mp.add_part 'attach', 'ファイルの添付'.toeuc

    Net::HTTP.start(uri.host){|http|
      header = {
        'Authorization' => "Basic #{auth}==",
        'content-type' => "multipart/form-data; boundary=#{mp.boundary}"
      }
      res = http.post(uri.path, mp.to_str, header)
      puts res.message
      puts res.body if res.code != '200'
    }
  }
end

pn = ARGV.shift
upload(pn, ARGV)
```

