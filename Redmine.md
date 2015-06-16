## How to get Redmine to Receive Emails

redmine user's crontab:
```
MAILTO=dhafer@boondockwalker.com
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/bin/X11:/usr/games

# m h  dom mon dow   command
*/15 * * * * rake -f /home/redmine/redmine.boondockstaging.com/Rakefile redmine:email:receive_imap RAILS_ENV="production" host=imap.gmail.com port=993 ssl=1 username=boondoc4@boondockwalker.com password=... > /dev/null
```

## How to Merge Redmine Users

```
#!ruby
def User.merge( keep_id, delete_id )
  User.transaction do
    [ 
      [ WikiContent::Version, "author_id" ],
      [ WikiContent, "author_id" ],
      [ Watcher, "user_id" ],
      [ UserPreference, "user_id" ],
      [ Token, "user_id" ],
      [ TimeEntry, "user_id" ],
      [ Query, "user_id" ],
      [ News, "author_id" ],
      [ Message, "author_id" ],
      [ Member, "user_id" ],
      [ Journal, "user_id" ],
      [ IssueCategory, "assigned_to_id" ],
      [ Issue, "author_id" ],
      [ Issue, "assigned_to_id" ],
      [ Comment, "author_id" ],
      [ Attachment, "author_id" ]
    ].each do |model_class, fk|
      model_class.all( :conditions => { fk => delete_id } ).each do |m|
        m.update_attributes! fk => keep_id
      end
    end
    
    User.find( delete_id ).destroy
  end
end
```

## How to Script Creating Issues

This example uses ruby and cURL to crease issues.

```
#!ruby
(421..455).each do |n|
  system <<-END_CMD
    curl --cookie _session_id=4f26f96127fb4a1ff3fce8a6c3b37372 \
    -F issue[tracker_id]="7" \
    -F issue[subject]="Page #{n}" \
    -F issue[description]="[[Page #{n}]]" \
    -F issue[status_id]]="1" \
    -F issue[priority_id]="4" \
    -F issue[assigned_to_id]="" \
    -F issue[category_id]="" \
    -F issue[fixed_version_id]="26" \
    -F issue[start_date]="2008-11-10" \
    -F issue[due_date]="" \
    -F issue[estimated_hours]="" \
    -F issue[done_ratio]="0" http://redmine.boondockstaging.com/projects/project_name/issues/new
  END_CMD
end
```

## How to Script Attaching Files

```
curl --cookie _session_id=4f26f96127fb4a1ff3fce8a6c3b37372 -F attachments[1][file]=@"./Tutoring.pdf" http://redmine.boondockstaging.com/wiki/redmine-wiki/Policies/add_attachment
```

## Integration with Git

Git user needs to be able to sudo to the redmine user. Edit the sudoers to allow this.
```
visudo
```

Add the following line:
```
git ALL=(redmine) NOPASSWD: /var/www/redmine/redmine-fetch-changesets
```

/var/www/redmine/redmine-fetch-changesets
```
#!/bin/sh

# set path because SVN clears it
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games

cd /var/www/redmine/redmine.boondockstaging.com/
script/runner "Repository.fetch_changesets" -e production
```

Add the following line to hooks/post-receive in the repository to be linked with Redmine.
```
sudo -u redmine /var/www/redmine/redmine-fetch-changesets &
```

The ampersand to fork at the end is so pushes aren't delayed while Redmine is updating.