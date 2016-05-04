This script allow clean removed externally users from the repository:

'''python
import qsAPI

qrs=qsAPI.QRS(proxy='hostname', certificate='PATH\\client.pem')

users=qrs.UserGet(pFilter="removedExternally eq True")

for u in users:
    u.UserDelete(u['id'])

'''