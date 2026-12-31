---
name: publish-nuvie
description: Check an existing Nuvies project or ZIP, create and verify a new private preview, or help a creator confirm a publication, removal or extension permission.
---

# Preview and publish a Nuvie

1. Use connection_status and the normal OAuth sign-in. Never request keys or credentials. Check list_studio and get_project or get_build. Identify the requested work by project and version, not just title. Ask if multiple candidates remain.
2. Use upload_zip with the current project_id, version, base_build_id and a short changes note for an extension. Preserve the earlier build. Use upload_original only for an authorized independent work. Inspect source and credits. If the client cannot provide a large binary package, send the creator to Studio for that upload. Use file patches when possible.
3. Check get_build. Send the creator their exact private preview_url. State the visibility, VR detection and tests performed. Never move it to another host. A preview does not authorize release.
4. For an explicitly requested publication, use publish_nuvie with the reviewed build_id and digest. For a background worker use submit_for_review if required. Use manage_extensions to request the owner's decision about sharing a published original. For an explicit removal request use unpublish_nuvie or discard_preview with that exact build and digest.
5. These tools open the correct confirmation step in Studio. Give the confirmation_url to the creator and explain the pending action. Verify the resulting status separately. Do not claim success from a link.
